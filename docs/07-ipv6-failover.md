# Продвинутый уровень. Резервный канал IPv6 + XHTTP и автопереключение (failover)

```text
[Ваш компьютер / Телефон (IPv4, алиасы НЕ меняются)]
        │
        │  Плечо 1: HTTP / SOCKS5 (логин + пароль)
        ▼
[Российский VPS (Xray, systemd) — observatory + balancer leastPing]
        │
        ├──► Канал 1 (IPv4): VLESS + Reality + TCP Vision ──► [Зарубежный VPS: xray-reality]
        │
        └──► Канал 2 (IPv6): VLESS + Reality + XHTTP      ──► [Зарубежный VPS: xray-reality-v6 (ForceIPv4)]
                                                                       │
                                                                       ▼
                                                            Интернет (выходной IP всегда = FOREIGN_IP)
```

**Зачем это нужно:**
- Если у вас уже настроена связка из двух серверов ([Вариант 2](03-cascade-bridge.md)), вы можете **бесплатно** добавить второй независимый канал между российским мостом и зарубежным VPS — по **IPv6** и на другом транспорте (**XHTTP** с другим SNI).
- **Защита от блокировок IPv4 и DPI:** массовые блокировки РКН по IP чаще всего бьют именно по IPv4, а трафик по IPv6 нередко ходит по другим магистральным маршрутам. Балансировщик `leastPing` каждые 30 секунд замеряет задержку обоих каналов и направляет трафик туда, где пинг ниже (может использовать IPv6 + XHTTP и в штатном режиме), а при отказе любого из каналов сам переключает трафик на живой.
- **Выходной IP для AI-сервисов не меняется:** на новом IPv6-контейнере включён `ForceIPv4` — наружу в интернет трафик по-прежнему уходит со старого IPv4 зарубежного сервера (`FOREIGN_IP`), так что Claude, Codex и другие сервисы не увидят «прыгающего» IP или датацентрового IPv6.
- **Клиенту IPv6 не нужен:** ваш домашний Wi-Fi и мобильный интернет продолжают работать по IPv4, локальные алиасы менять не придётся.
- **Без прерывания работы:** старый IPv4-контейнер на зарубежном сервере вообще не трогается, новый канал проверяется сбоку на временном порту, а переключение российского моста защищено 120-секундным таймером автоотката.

### Что понадобится
- Работающий каскадный мост из [docs/03-cascade-bridge.md](03-cascade-bridge.md).
- Нативный **IPv6** на **обоих** серверах (российском и зарубежном).
- Свежий Xray с поддержкой `xhttp` (на российском VPS проверьте `/usr/local/bin/xray version`, при необходимости обновите официальным скриптом; на зарубежном обновите образ `docker pull ghcr.io/xtls/xray-core:latest`).
- Отдельный свободный случайный порт `REALITY_V6_PORT` из диапазона `20000–60000` (например, `25443`).

---

## Шаг 0. Проверьте IPv6 и выберите SNI

### 0.1. Проверьте наличие глобального IPv6 на обоих серверах

Выполните **на зарубежном VPS**, а затем **на российском VPS**:

```bash
ip -6 addr show scope global
```

В выводе должна быть строка `inet6 ... scope global` (адрес не начинается на `fe80::`). Запишите глобальный IPv6-адрес зарубежного сервера — дальше он называется `FOREIGN_IPV6` (например, `2001:db8:1:2::1`, **без `/64` в конце**).

> **Подсказка про панель хостера:** многие зарубежные хостеры выдают сразу подсеть `/64` (диапазон адресов). Если IPv6 уже включён в панели, поля вроде `Interface ID` и `Reverse DNS` заполнять **не нужно** — они нужны только для почтовых серверов.

### 0.2. Проверьте связь по IPv6 с российского VPS до зарубежного

На **российском VPS**:

```bash
ping -6 -c 4 FOREIGN_IPV6
```

Должны приходить ответы с `0% packet loss`. *(Пинг по IPv6 может немного отличаться от IPv4 — это нормально и подтверждает, что пакеты идут по другому маршруту.)*

### 0.3. Подберите и проверьте `YOUR_V6_SNI`

Чтобы каналы не совпадали по маскировке с основным `www.microsoft.com`, выберите для IPv6-канала **другой** крупный сайт с поддержкой **TLS 1.3 + X25519 + HTTP/2 (`h2`)** (например, `www.apple.com` или `dl.google.com`).

Проверьте кандидатов прямо с **зарубежного VPS**:

```bash
for sni in www.apple.com dl.google.com; do
  echo "=== $sni ==="
  echo | openssl s_client -connect "$sni:443" -servername "$sni" -tls1_3 -alpn h2 2>/dev/null \
    | grep -E 'Protocol|Server Temp Key|ALPN protocol'
  curl -sS -o /dev/null --http2 -w "HTTP=%{http_code} TLS=%{time_appconnect}s Total=%{time_total}s\n" "https://$sni"
done
```

Хороший кандидат показывает: `Protocol : TLSv1.3`, `X25519`, `ALPN protocol: h2`, быстрый ответ (`TLS` до ~50–100 мс) и код `200` (или `301`/`302`, без `403`/`404`). Подставьте выбранный домен вместо `YOUR_V6_SNI`.

---

## Часть 1. Изолированный IPv6-контейнер на зарубежном VPS

> Действующий контейнер `xray-reality` (порт `REALITY_PORT`, IPv4) **не останавливаем и не изменяем** — новый канал поднимается рядом в отдельной папке `~/xray-reality-v6`.

Подключитесь к **зарубежному VPS** по SSH.

### 1.1. Проверьте, что `REALITY_V6_PORT` свободен, и создайте папку

```bash
ss -tln | grep :REALITY_V6_PORT || echo "PORT_IS_FREE"
mkdir -p ~/xray-reality-v6 && chmod 700 ~/xray-reality-v6 && cd ~/xray-reality-v6
```

### 1.2. Сгенерируйте новые ключи для IPv6-канала

Запишите 4 значения:

```bash
# 1) Новый UUID (YOUR_V6_UUID):
docker run --rm ghcr.io/xtls/xray-core:latest uuid

# 2) Новая пара x25519 (PrivateKey -> зарубежный VPS, Password (PublicKey) -> российский VPS):
docker run --rm ghcr.io/xtls/xray-core:latest x25519

# 3) Новый Short ID (YOUR_V6_SHORT_ID):
openssl rand -hex 8

# 4) Случайный путь для XHTTP (YOUR_XHTTP_PATH, без ведущего слеша):
echo "x-$(openssl rand -hex 6)"
```

> **Обратите внимание:** в свежем Xray вывод `x25519` содержит строки `PrivateKey:` и `Password (PublicKey):`. Значение `Password (PublicKey)` — это и есть `YOUR_V6_PUBLIC_KEY` для российского сервера.

### 1.3. Создайте `config.json` и `docker-compose.yml`

Создайте `~/xray-reality-v6/config.json` (шаблон: [templates/xray-failover/foreign-v6-config.json](../templates/xray-failover/foreign-v6-config.json)):

```bash
nano ~/xray-reality-v6/config.json
```

Вставьте содержимое, заменив плейсхолдеры `FOREIGN_IPV6`, `REALITY_V6_PORT`, `YOUR_V6_UUID`, `YOUR_XHTTP_PATH`, `YOUR_V6_SNI`, `YOUR_V6_PRIVATE_KEY` и `YOUR_V6_SHORT_ID`:

```json
{
  "log": {
    "access": "none",
    "loglevel": "warning"
  },
  "inbounds": [
    {
      "tag": "vless-reality-xhttp-v6",
      "listen": "FOREIGN_IPV6",
      "port": REALITY_V6_PORT,
      "protocol": "vless",
      "settings": {
        "clients": [
          {
            "id": "YOUR_V6_UUID"
          }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "xhttp",
        "xhttpSettings": {
          "path": "/YOUR_XHTTP_PATH",
          "mode": "auto"
        },
        "security": "reality",
        "realitySettings": {
          "show": false,
          "target": "YOUR_V6_SNI:443",
          "xver": 0,
          "serverNames": [
            "YOUR_V6_SNI"
          ],
          "privateKey": "YOUR_V6_PRIVATE_KEY",
          "shortIds": [
            "YOUR_V6_SHORT_ID"
          ]
        }
      },
      "sniffing": {
        "enabled": true,
        "destOverride": [
          "http",
          "tls",
          "quic"
        ]
      }
    }
  ],
  "outbounds": [
    {
      "tag": "direct",
      "protocol": "freedom",
      "settings": {},
      "streamSettings": {
        "sockopt": {
          "domainStrategy": "ForceIPv4"
        }
      }
    },
    {
      "tag": "block",
      "protocol": "blackhole"
    }
  ],
  "routing": {
    "domainStrategy": "AsIs",
    "rules": [
      {
        "type": "field",
        "ip": [
          "127.0.0.0/8",
          "::1/128",
          "169.254.0.0/16",
          "fe80::/10"
        ],
        "outboundTag": "block"
      }
    ]
  }
}
```

> **Четыре важные детали этого конфига:**
> 1. В `listen` адрес `FOREIGN_IPV6` указывается **без квадратных скобок** (например, `"2001:db8:1:2::1"`).
> 2. Для транспорта `xhttp` поле `"flow": "xtls-rprx-vision"` **не** указывается.
> 3. `"sockopt": { "domainStrategy": "ForceIPv4" }` гарантирует, что контейнер в режиме `network_mode: host` будет выходить наружу в интернет **строго по IPv4** (с вашего привычного `FOREIGN_IP`).
> 4. Блок `routing` + `blackhole` закрывает доступ через прокси к локальным сервисам хоста (`127.0.0.1` / `::1`, важно при `network_mode: host`), а `"access": "none"` не даёт логам разрастаться от проверок `observatory`.

Выставьте права на файл (папка `700` закрывает доступ другим пользователям на хосте, а `644` позволяет не-root пользователю внутри Docker-контейнера прочитать конфиг):

```bash
chmod 644 ~/xray-reality-v6/config.json
```

Создайте `~/xray-reality-v6/docker-compose.yml` (шаблон: [templates/xray-failover/foreign-v6-docker-compose.yml](../templates/xray-failover/foreign-v6-docker-compose.yml)):

```bash
nano ~/xray-reality-v6/docker-compose.yml
```

```yaml
services:
  xray-reality-v6:
    image: ghcr.io/xtls/xray-core:latest
    container_name: xray-reality-v6
    restart: unless-stopped
    network_mode: host
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
    volumes:
      - ./config.json:/etc/xray/config.json:ro
    command: ["run", "-c", "/etc/xray/config.json"]
```

### 1.4. Проверьте конфиг, запустите контейнер и откройте порт

```bash
# Проверка синтаксиса (должно вывести Configuration OK.):
docker run --rm -v "$PWD/config.json:/etc/xray/config.json:ro" \
  ghcr.io/xtls/xray-core:latest run -test -c /etc/xray/config.json

# Запуск нового контейнера (старый xray-reality продолжает работать):
docker compose up -d
docker ps --filter "name=xray-reality"
ss -tuln | grep -E "REALITY_PORT|REALITY_V6_PORT"
```

Если на зарубежном сервере **уже включён** `ufw`, проверьте, что в `/etc/default/ufw` указано `IPV6=yes`, и разрешите новый порт *(если `ufw` выключен — **не** включайте его без проверки правил для всех уже работающих портов)*:

```bash
if sudo ufw status | grep -q "Status: active"; then
  sudo ufw allow REALITY_V6_PORT/tcp comment 'Xray VLESS Reality XHTTP IPv6'
else
  echo "ufw inactive — skipped"
fi
```

---

## Часть 2. Безударная проверка IPv6-канала с российского VPS

> Боевой `xray.service` на российском VPS пока **не трогаем** — тестируем новый канал через временный локальный порт `127.0.0.1:18491`.

Подключитесь к **российскому VPS** по SSH.

### 2.1. Проверьте TCP-доступность порта по IPv6

```bash
nc -6 -zv -w 5 FOREIGN_IPV6 REALITY_V6_PORT
```

### 2.2. Протестируйте туннель и проверьте выход строго по IPv4

Создайте временный файл `/tmp/xray-v6-test.json` сразу с правами `600` (подставьте ваши значения):

```bash
install -m 600 /dev/null /tmp/xray-v6-test.json && nano /tmp/xray-v6-test.json
```

```json
{
  "log": {
    "loglevel": "warning"
  },
  "inbounds": [
    {
      "tag": "test-http-in",
      "listen": "127.0.0.1",
      "port": 18491,
      "protocol": "http",
      "settings": {
        "allowTransparent": false
      }
    }
  ],
  "outbounds": [
    {
      "tag": "f1-ipv6-xhttp",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "FOREIGN_IPV6",
            "port": REALITY_V6_PORT,
            "users": [
              {
                "id": "YOUR_V6_UUID",
                "encryption": "none"
              }
            ]
          }
        ]
      },
      "streamSettings": {
        "network": "xhttp",
        "xhttpSettings": {
          "path": "/YOUR_XHTTP_PATH",
          "mode": "auto"
        },
        "security": "reality",
        "realitySettings": {
          "show": false,
          "fingerprint": "chrome",
          "serverName": "YOUR_V6_SNI",
          "publicKey": "YOUR_V6_PUBLIC_KEY",
          "shortId": "YOUR_V6_SHORT_ID",
          "spiderX": ""
        }
      }
    }
  ]
}
```

Запустите временный Xray, проверьте туннель и сразу уберите за собой:

```bash
/usr/local/bin/xray run -test -format json -config /tmp/xray-v6-test.json
/usr/local/bin/xray run -config /tmp/xray-v6-test.json >/tmp/xray-v6-test.log 2>&1 &
TEST_PID=$!
sleep 2

# 1) Проверка IPv4-эндпоинта (должен вернуть FOREIGN_IP):
curl -fsS --max-time 10 -x http://127.0.0.1:18491 https://api.ipify.org; echo

# 2) Критическая проверка dual-stack эндпоинта (ДОЛЖЕН вернуть FOREIGN_IP, а не IPv6!):
curl -fsS --max-time 10 -x http://127.0.0.1:18491 https://api64.ipify.org; echo

# 3) Проверка gstatic/generate_204, который использует observatory (должен вернуть 204):
curl -sS -o /dev/null -w "http=%{http_code} total=%{time_total}s\n" --max-time 10 -x http://127.0.0.1:18491 https://www.gstatic.com/generate_204

# Остановка и очистка временных файлов:
kill "$TEST_PID" 2>/dev/null || true
rm -f /tmp/xray-v6-test.json /tmp/xray-v6-test.log
```

**Не переходите к Части 3**, пока оба запроса (`api.ipify.org` и `api64.ipify.org`) не вернут именно ваш `FOREIGN_IP`, а `gstatic` — `http=204`.

---

## Часть 3. Безопасное обновление российского VPS (с автооткатом на 120 сек)

Подключитесь к **российскому VPS** по SSH.

### 3.1. Сделайте резервную копию текущего рабочего конфига

```bash
sudo cp -a /usr/local/etc/xray/config.json /usr/local/etc/xray/config.json.bak
```

### 3.2. Подготовьте новый конфиг `config.new.json`

> **Важно:** временный файл должен иметь расширение **`.json`** (иначе `xray run -test` не определит формат файла без флага `-format json`).

Скопируйте оригинал с сохранением владельца/прав и откройте его (полный шаблон: [templates/xray-failover/ru-failover-config.json](../templates/xray-failover/ru-failover-config.json)):

```bash
sudo cp -a /usr/local/etc/xray/config.json /usr/local/etc/xray/config.new.json
sudo nano /usr/local/etc/xray/config.new.json
```

Структура итогового конфига (сохраните свои существующие `inbounds` и параметры IPv4-туннеля, переименовав тег IPv4 outbound в `"f1-ipv4-vision"`, и добавьте `"f1-ipv6-xhttp"`, `"observatory"` и `"routing"`):

```json
{
  "log": {
    "access": "none",
    "loglevel": "warning"
  },
  "inbounds": [
    {
      "tag": "http-in",
      "listen": "0.0.0.0",
      "port": HTTP_PORT,
      "protocol": "http",
      "settings": {
        "accounts": [
          {
            "user": "PROXY_LOGIN",
            "pass": "PROXY_PASSWORD"
          }
        ],
        "allowTransparent": false
      }
    },
    {
      "tag": "socks-in",
      "listen": "0.0.0.0",
      "port": SOCKS_PORT,
      "protocol": "socks",
      "settings": {
        "auth": "password",
        "accounts": [
          {
            "user": "PROXY_LOGIN",
            "pass": "PROXY_PASSWORD"
          }
        ],
        "udp": true
      }
    }
  ],
  "outbounds": [
    {
      "tag": "f1-ipv4-vision",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "FOREIGN_IP",
            "port": REALITY_PORT,
            "users": [
              {
                "id": "YOUR_UUID",
                "encryption": "none",
                "flow": "xtls-rprx-vision"
              }
            ]
          }
        ]
      },
      "streamSettings": {
        "network": "tcp",
        "security": "reality",
        "realitySettings": {
          "show": false,
          "fingerprint": "chrome",
          "serverName": "www.microsoft.com",
          "publicKey": "YOUR_PUBLIC_KEY",
          "shortId": "YOUR_SHORT_ID",
          "spiderX": ""
        }
      }
    },
    {
      "tag": "f1-ipv6-xhttp",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "FOREIGN_IPV6",
            "port": REALITY_V6_PORT,
            "users": [
              {
                "id": "YOUR_V6_UUID",
                "encryption": "none"
              }
            ]
          }
        ]
      },
      "streamSettings": {
        "network": "xhttp",
        "xhttpSettings": {
          "path": "/YOUR_XHTTP_PATH",
          "mode": "auto"
        },
        "security": "reality",
        "realitySettings": {
          "show": false,
          "fingerprint": "chrome",
          "serverName": "YOUR_V6_SNI",
          "publicKey": "YOUR_V6_PUBLIC_KEY",
          "shortId": "YOUR_V6_SHORT_ID",
          "spiderX": ""
        }
      }
    }
  ],
  "observatory": {
    "subjectSelector": [
      "f1-"
    ],
    "probeURL": "https://www.gstatic.com/generate_204",
    "probeInterval": "30s",
    "enableConcurrency": true
  },
  "routing": {
    "domainStrategy": "AsIs",
    "balancers": [
      {
        "tag": "f1-balancer",
        "selector": [
          "f1-"
        ],
        "strategy": {
          "type": "leastPing"
        },
        "fallbackTag": "f1-ipv4-vision"
      }
    ],
    "rules": [
      {
        "type": "field",
        "inboundTag": [
          "http-in",
          "socks-in"
        ],
        "balancerTag": "f1-balancer"
      }
    ]
  }
}
```

### 3.3. Проверьте синтаксис, поставьте автооткат и примените конфиг

```bash
# 1) Проверка синтаксиса ДО перезапуска (должно вывести Configuration OK.):
sudo /usr/local/bin/xray run -test -format json -config /usr/local/etc/xray/config.new.json

# 2) Страховочный таймер автоотката на 120 секунд (если что-то сломается — вернёт .bak сам):
sudo systemd-run --unit=xray-rollback --on-active=120s \
  /bin/sh -c 'cp -a /usr/local/etc/xray/config.json.bak /usr/local/etc/xray/config.json && systemctl restart xray'

# 3) Атомарная замена конфига и рестарт:
sudo mv /usr/local/etc/xray/config.new.json /usr/local/etc/xray/config.json
sudo chown --reference=/usr/local/etc/xray/config.json.bak /usr/local/etc/xray/config.json
sudo chmod --reference=/usr/local/etc/xray/config.json.bak /usr/local/etc/xray/config.json
sudo systemctl restart xray
sudo systemctl is-active xray
```

### 3.4. Проверьте боевые порты и снимите таймер автоотката

```bash
# HTTP-прокси (должен вернуть FOREIGN_IP):
curl -fsS --max-time 10 -x "http://PROXY_LOGIN:PROXY_PASSWORD@127.0.0.1:HTTP_PORT" https://api64.ipify.org; echo

# SOCKS5-прокси (должен вернуть FOREIGN_IP):
curl -fsS --max-time 10 -x "socks5h://PROXY_LOGIN:PROXY_PASSWORD@127.0.0.1:SOCKS_PORT" https://api64.ipify.org; echo

# Без пароля должен вернуться код 407:
curl -s -o /dev/null -w "%{http_connect}\n" -x "http://127.0.0.1:HTTP_PORT" https://api.ipify.org
```

Если всё вернуло ожидаемые ответы — **отмените таймер автоотката**:

```bash
sudo systemctl stop xray-rollback.timer
```

---

## Часть 4. Проверка обоих каналов в работе и откат (Rollback)

### Проверка, что `observatory` держит оба канала активными

На **российском VPS** выполните:

```bash
ss -tn | grep -E "REALITY_PORT|REALITY_V6_PORT"
```

В выводе будут видны активные (`ESTAB`) соединения к вашему зарубежному серверу и по IPv4 (`:REALITY_PORT`), и по IPv6 (`:REALITY_V6_PORT`).

### Быстрый откат (если захочется вернуть всё как было)

- **На российском VPS:**
  ```bash
  sudo systemctl stop xray-rollback.timer 2>/dev/null || true
  sudo cp -a /usr/local/etc/xray/config.json.bak /usr/local/etc/xray/config.json
  sudo systemctl restart xray
  ```
- **На зарубежном VPS** *(старый `xray-reality` при этом не затрагивается)*:
  ```bash
  cd ~/xray-reality-v6 && docker compose down
  rm -rf ~/xray-reality-v6
  ```
