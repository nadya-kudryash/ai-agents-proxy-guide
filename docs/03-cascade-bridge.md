# Шаг 2Б (Вариант 2). Каскадный прокси через российский мост (VLESS + Reality)

```text
[Ваш компьютер / Телефон (Wi-Fi или мобильный интернет)]
        │
        │  Плечо 1: HTTP / SOCKS5 (логин + пароль)
        ▼
[Российский VPS (Xray, systemd)]
        │
        │  Плечо 2: VLESS + Reality (зашифровано, маскировка под HTTPS)
        ▼
[Зарубежный VPS (Xray в Docker)] ──► Интернет
```

**Когда подходит:** если с мобильного интернета или у вашего провайдера прямой доступ к зарубежному серверу не работает (не открываются прокси и даже SSH).  
Трафик идёт сначала на российский VPS (до него связь стабильная), а оттуда по зашифрованному туннелю **VLESS + Reality** на ваш зарубежный VPS.

### Что понадобится
- **Российский VPS** (Ubuntu 24.04/22.04), настроенный по [Шагу 1](01-server-hardening.md).
- **Зарубежный VPS** (Ubuntu 24.04/22.04) с установленным Docker ([Шаг 1](01-server-hardening.md)).
- Существующие сервисы на зарубежном VPS (боты, сайты, порт `443`) **не пострадают** — `Xray` работает в отдельном Docker-контейнере на отдельном случайном порту `REALITY_PORT` (например, `24443`).
- Для входа на российский мост выберите два случайных порта: `HTTP_PORT` (например, `31001`) и `SOCKS_PORT` (например, `31002`). **Не используйте `3128`, `1080`, `8080`.**

---

## Часть 1. Настройка зарубежного VPS (принимает VLESS + Reality)

Подключитесь к зарубежному серверу по SSH.

### 1.1. Проверьте, что выбранный `REALITY_PORT` свободен

Подставьте свой порт вместо `REALITY_PORT` (например, `24443`):

```bash
ss -tln | grep :REALITY_PORT || echo "PORT_IS_FREE"
```

Если вывело `PORT_IS_FREE` — порт свободен. Если занят — выберите любой другой из `20000–60000`.

### 1.2. Скачайте образ Xray и сгенерируйте криптографические ключи

```bash
mkdir -p ~/xray-reality && cd ~/xray-reality
docker pull ghcr.io/xtls/xray-core:latest
```

Сгенерируйте 3 значения и **запишите их** в блокнот:

```bash
# 1) UUID:
docker run --rm ghcr.io/xtls/xray-core:latest uuid

# 2) Пара ключей x25519 (PrivateKey — для зарубежного сервера, Password/PublicKey — для российского):
docker run --rm ghcr.io/xtls/xray-core:latest x25519

# 3) Short ID (16 символов):
openssl rand -hex 8
```

### 1.3. Создайте `config.json` и `docker-compose.yml`

Создайте `~/xray-reality/config.json` (шаблон: [templates/xray-cascade/foreign-config.json](../templates/xray-cascade/foreign-config.json)):

```bash
nano ~/xray-reality/config.json
```

Вставьте содержимое, заменив `YOUR_UUID`, `YOUR_PRIVATE_KEY` и `YOUR_SHORT_ID` на значения с шага 1.2:

```json
{
  "log": {
    "access": "none",
    "loglevel": "warning"
  },
  "inbounds": [
    {
      "tag": "vless-reality",
      "listen": "0.0.0.0",
      "port": REALITY_PORT,
      "protocol": "vless",
      "settings": {
        "clients": [
          {
            "id": "YOUR_UUID",
            "flow": "xtls-rprx-vision"
          }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "tcp",
        "security": "reality",
        "realitySettings": {
          "show": false,
          "dest": "www.microsoft.com:443",
          "xver": 0,
          "serverNames": [
            "www.microsoft.com"
          ],
          "privateKey": "YOUR_PRIVATE_KEY",
          "shortIds": [
            "YOUR_SHORT_ID"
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
      "protocol": "freedom"
    }
  ]
}
```

Создайте `~/xray-reality/docker-compose.yml` (шаблон: [templates/xray-cascade/foreign-docker-compose.yml](../templates/xray-cascade/foreign-docker-compose.yml)):

```bash
nano ~/xray-reality/docker-compose.yml
```

```yaml
services:
  xray-reality:
    image: ghcr.io/xtls/xray-core:latest
    container_name: xray-reality
    restart: unless-stopped
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
    ports:
      - "REALITY_PORT:REALITY_PORT/tcp"
    volumes:
      - ./config.json:/etc/xray/config.json:ro
    command: ["run", "-c", "/etc/xray/config.json"]
```

### 1.4. Проверьте конфиг, запустите контейнер и откройте порт

```bash
# Проверка синтаксиса конфига (должно написать Configuration OK.)
docker run --rm -v "$PWD/config.json:/etc/xray/config.json:ro" ghcr.io/xtls/xray-core:latest run -test -c /etc/xray/config.json

# Запуск
docker compose up -d
docker ps --filter "name=xray-reality"
```

Если на зарубежном сервере включён `ufw`, откройте `REALITY_PORT/tcp`:

```bash
sudo ufw status | grep -q "Status: active" && sudo ufw allow REALITY_PORT/tcp comment 'Xray VLESS Reality'
```

---

## Часть 2. Настройка российского VPS (мост HTTP + SOCKS5)

Подключитесь к **российскому VPS** по SSH.

### 2.1. Установите официальный `Xray`

```bash
sudo bash -c "$(curl -fsSL https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install
```

### 2.2. Придумайте логин и сложный пароль для прокси

Можно сгенерировать прямо на сервере (только буквы и цифры — удобно для URL):

```bash
python3 -c "import secrets, string; a=string.ascii_letters+string.digits; print('LOGIN: px_'+''.join(secrets.choice(a) for _ in range(8))); print('PASS:  '+''.join(secrets.choice(a) for _ in range(20)))"
```

### 2.3. Настройте `/usr/local/etc/xray/config.json`

Откройте конфиг (шаблон: [templates/xray-cascade/ru-config.json](../templates/xray-cascade/ru-config.json)):

```bash
sudo nano /usr/local/etc/xray/config.json
```

Замените содержимое (подставьте `PROXY_LOGIN`, `PROXY_PASSWORD`, `FOREIGN_IP`, `YOUR_UUID`, `YOUR_PUBLIC_KEY` и `YOUR_SHORT_ID`):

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
      "tag": "vless-reality-out",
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
    }
  ]
}
```

> **Обратите внимание:** на зарубежном сервере указывается `privateKey`, а на российском — `publicKey` (поле `Password` / `PublicKey` из вывода `x25519`).

### 2.4. Проверьте, запустите и откройте порты в `ufw`

```bash
sudo /usr/local/bin/xray run -test -config /usr/local/etc/xray/config.json
sudo systemctl enable --now xray
sudo systemctl restart xray
sudo systemctl status xray --no-pager

sudo ufw allow HTTP_PORT/tcp comment 'Cascade HTTP proxy'
sudo ufw allow SOCKS_PORT/tcp comment 'Cascade SOCKS5 proxy'
sudo ufw allow SOCKS_PORT/udp comment 'Cascade SOCKS5 UDP'
```

*(Правило `SOCKS_PORT/udp` нужно только для UDP-трафика в SOCKS5 — звонки/игры. Если пользуетесь только сайтами и CLI, его можно не добавлять.)*

---

## Часть 3. Проверка работы всей цепочки

Выполните с **вашего компьютера** (или устройства на мобильном интернете):

```bash
# HTTP-прокси (должен вернуть IP ЗАРУБЕЖНОГО сервера)
curl -x "http://PROXY_LOGIN:PROXY_PASSWORD@RU_IP:HTTP_PORT" https://api.ipify.org

# SOCKS5-прокси (должен вернуть IP ЗАРУБЕЖНОГО сервера)
curl -x "socks5h://PROXY_LOGIN:PROXY_PASSWORD@RU_IP:SOCKS_PORT" https://api.ipify.org

# Проверка защиты: без пароля должен вернуться код 407
curl -s -o /dev/null -w "%{http_connect}\n" -x "http://RU_IP:HTTP_PORT" https://api.ipify.org
```

> [!WARNING]
> **Важно про безопасность первого плеча:** между вами и российским VPS логин и пароль от HTTP/SOCKS5-прокси передаются без дополнительного шифрования. Для домашнего и мобильного интернета это нормально, но **не используйте этот прокси в открытых публичных Wi-Fi сетях** (кафе, аэропорты, отели, ТЦ, коворкинги, метро/поезда) — злоумышленник в той же сети может перехватить логин и пароль прокси.
>
> Чтобы зашифровать первое плечо без установки VPN-клиентов на компьютер, добавьте скрытый HTTPS-прокси на порту `443` 👉 [docs/08-https-proxy.md](08-https-proxy.md).

---

**Дальше:** настройте удобные алиасы на компьютере 👉 [docs/04-client-usage.md](04-client-usage.md).

> **Хотите повысить устойчивость моста к блокировкам?** Добавьте второй независимый канал по **IPv6 + XHTTP** с автоматическим переключением (бесплатно на тех же двух серверах) 👉 [docs/07-ipv6-failover.md](07-ipv6-failover.md).
>
> **Хотите зашифровать первое плечо (публичные Wi-Fi + защита от ботов без клиентских программ)?** Добавьте скрытый **HTTPS-прокси на порту `443`** без домена (`Caddy + forwardproxy`) 👉 [docs/08-https-proxy.md](08-https-proxy.md).
