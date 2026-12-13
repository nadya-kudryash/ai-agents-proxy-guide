# Продвинутый уровень. Скрытый HTTPS-прокси на порту `443` без домена (`Caddy + forwardproxy`)

```text
[Ваш компьютер — 0 клиентских программ, только HTTPS_PROXY=https://...]
        │
        │  Плечо 1: TLS 1.3 + HTTP/2 (порт 443, доверенный IP-сертификат Let's Encrypt)
        ▼
[Входной VPS: Caddy + forwardproxy (probe_resistance)]
        ├── без пароля / сканеры / боты ──► статическая страница 200 OK (НИКОГДА не отдаёт 407)
        └── с вашим паролем             ──► локально 127.0.0.1:HTTP_PORT (внутри памяти сервера)
                                                  │
                                                  ▼
                                 [Ваш существующий Xray (Вариант 2) или 3proxy (Вариант 1)]
                                                  │
                                                  ▼
                                        Интернет (выходной IP = FOREIGN_IP)
```

**Зачем это нужно:**
- **Шифрует первое плечо без VPN-клиентов на компьютере:** логин/пароль прокси и целевые домены в `CONNECT`-запросах больше не летят по сети в открытом виде — можно безопасно работать даже из публичных Wi-Fi (кафе, отели, аэропорты), а локальные алиасы (`claude`, `codex`, `agy`) продолжают работать без установки дополнительных программ.
- **Без домена и без открытия порта `80`:** с 2026 года **Let's Encrypt** выдаёт бесплатные доверенные TLS-сертификаты **прямо на публичный IP-адрес** (профиль `shortlived`, срок жизни ~6 дней). Встроенный ACME-клиент `Caddy` сам получает и продлевает сертификат прямо на порту **`443`** по протоколу `tls-alpn-01` — без `acme.sh`, без `cron`, без открытого `80` и без перезапуска `Xray`/`3proxy`.
- **Защита от ботов и сканеров (`probe_resistance`):** обычный HTTPS-прокси без пароля отвечает `407 Proxy Authentication Required`, сразу выдавая себя сканерам. `Caddy + forwardproxy` с `probe_resistance` на любой запрос без пароля притворяется обычным веб-сайтом (`200 OK` / `308 -> /`) и не пишет access-логи на диск.
- **Пробивает строгие Wi-Fi:** работает на стандартном порту **`443`**, который открыт почти во всех корпоративных и отельных сетях.
- **Ноль влияния на действующую связку:** `Xray` (включая [резервный IPv6-канал и failover](07-ipv6-failover.md)) и `3proxy` вообще не перенастраиваются; прежние порты `HTTP` и `SOCKS5` продолжают работать вдовесок *(после обкатки их при желании можно закрыть снаружи в `ufw`)*.

### На какой сервер ставить
- **Если у вас Вариант 2 (два сервера — [03-cascade-bridge.md](03-cascade-bridge.md)):** ставьте на **российский VPS (мост)** (`PROXY_IP = RU_IP`). Второе плечо (`VLESS + Reality`) до зарубежного сервера при этом никак не меняется и автоматически подхватывается через `127.0.0.1:HTTP_PORT`.
- **Если у вас Вариант 1 (один зарубежный сервер — [02-direct-proxy.md](02-direct-proxy.md)):** ставьте на **зарубежный VPS** (`PROXY_IP = FOREIGN_IP`), если порт `443` на нём свободен.

### Что понадобится
- Работающий прокси из [Варианта 1](02-direct-proxy.md) или [Варианта 2](03-cascade-bridge.md) (`HTTP_PORT`, `PROXY_LOGIN`, `PROXY_PASSWORD`).
- Свободный порт **`443/tcp`** на входном сервере (`PROXY_IP`).
- **Docker на вашем компьютере** (или любой отдельной Linux-машине) — только на 2 минуты, чтобы один раз собрать статический бинарник `caddy` с плагином `forwardproxy` и залить его на VPS.
  > **Почему не собираем на самом VPS:** на минимальном тарифе (1 ГБ RAM, 10 ГБ диска) компиляция Go занимает ~1–1.5 ГБ диска и может упереться в нехватку памяти (OOM). Готовый бинарник весит ~45–50 МБ, а сам `Caddy` в работе потребляет всего **~15–40 МБ RAM**.

---

## Шаг 0. Проверьте архитектуру, ресурсы и свободный порт `443`

Подключитесь к входному серверу (`PROXY_IP`) по SSH и выполните:

```bash
uname -m; nproc; free -h; df -h /
ss -tuln | grep ':443 ' || echo "PORT_443_IS_FREE"
```

Запомните архитектуру процессора из первой строки:
- `x86_64` → при сборке указывайте `GOARCH=amd64`;
- `aarch64` → при сборке указывайте `GOARCH=arm64`.

Убедитесь, что вывело `PORT_443_IS_FREE`, а на диске свободно хотя бы ~200–300 МБ.

---

## Часть 1. Локальная сборка бинарника `caddy` с плагином `forwardproxy`

Выполните **на вашем компьютере** (где установлен Docker). Если на сервере ARM (`aarch64`), замените `GOARCH=amd64` на `GOARCH=arm64`:

```bash
mkdir -p /tmp/caddy-build && cd /tmp/caddy-build

docker run --rm \
  -e GOOS=linux \
  -e GOARCH=amd64 \
  -e CGO_ENABLED=0 \
  -v "$PWD:/out" \
  caddy:builder \
  xcaddy build --with github.com/caddyserver/forwardproxy@caddy2 --output /out/caddy
```

Снимите файловые capabilities (`setcap`), которые Docker-образ вешает на бинарник (на сервере права на порт `443` безопаснее выдавать через `systemd`), проверьте наличие модуля `forward_proxy` и скопируйте бинарник на сервер:

```bash
# Создаём чистую копию без файловых xattr/capabilities:
cat /tmp/caddy-build/caddy > /tmp/caddy-build/caddy-clean
chmod 755 /tmp/caddy-build/caddy-clean

# Если архитектура вашего ПК совпадает с сервером — проверьте модуль сразу локально:
/tmp/caddy-build/caddy-clean version
/tmp/caddy-build/caddy-clean list-modules | grep forward_proxy
```

Должна вывестись строка `http.handlers.forward_proxy`.

Загрузите бинарник на входной сервер (подставьте ваш SSH-порт, пользователя и `PROXY_IP`, либо имя хоста из `~/.ssh/config`) и удалите временную папку:

```bash
scp -P SSH_PORT /tmp/caddy-build/caddy-clean YOUR_USER@PROXY_IP:/tmp/caddy
rm -rf /tmp/caddy-build
```

---

## Часть 2. Установка и настройка `Caddy` на сервере

Подключитесь к входному серверу (`PROXY_IP`) по SSH.

### 2.1. Установите бинарник и создайте системного пользователя `caddy`

```bash
sudo install -o root -g root -m 755 /tmp/caddy /usr/local/bin/caddy
rm -f /tmp/caddy

/usr/local/bin/caddy version
/usr/local/bin/caddy list-modules | grep forward_proxy
```

Создайте отдельного бесправного пользователя `caddy` и рабочие директории:

```bash
sudo groupadd --system caddy 2>/dev/null || true
sudo useradd --system --gid caddy --create-home --home-dir /var/lib/caddy \
  --shell /usr/sbin/nologin --comment "Caddy HTTPS proxy" caddy 2>/dev/null || true

sudo install -d -o root -g caddy -m 750 /etc/caddy
sudo install -d -o root -g caddy -m 755 /var/www/decoy
sudo install -d -o caddy -g caddy -m 750 /var/lib/caddy
```

### 2.2. Создайте тихую HTML-заглушку для сканеров и ботов

```bash
cat <<'EOF' | sudo tee /var/www/decoy/index.html >/dev/null
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Service</title>
  <style>
    body { font-family: system-ui, sans-serif; color: #333; max-width: 520px; margin: 12vh auto; padding: 0 16px; }
  </style>
</head>
<body>
  <h1>Service</h1>
  <p>Maintenance in progress.</p>
</body>
</html>
EOF
sudo chmod 644 /var/www/decoy/index.html
```

### 2.3. Создайте файл секретов `/etc/caddy/env`

Сгенерируйте отдельный логин и сложный пароль для HTTPS-прокси (только латинские буквы и цифры — чтобы не экранировать спецсимволы в URL):

```bash
python3 -c "import secrets, string; a=string.ascii_letters+string.digits; print('HTTPS_PROXY_USER=pxs_'+''.join(secrets.choice(a) for _ in range(8))); print('HTTPS_PROXY_PASS='+''.join(secrets.choice(a) for _ in range(24)))"
```

Создайте `/etc/caddy/env` сразу с ограниченными правами `640` (`root:caddy`, шаблон: [templates/caddy-https-proxy/env.example](../templates/caddy-https-proxy/env.example)):

```bash
sudo install -o root -g caddy -m 640 /dev/null /etc/caddy/env
sudo nano /etc/caddy/env
```

Вставьте и подставьте ваши значения (в `UPSTREAM_HTTP_PROXY` укажите креды и порт уже работающего на этом сервере `Xray` или `3proxy`):

```ini
HTTPS_PROXY_USER=pxs_YOUR_LOGIN
HTTPS_PROXY_PASS=YOUR_STRONG_24_CHAR_PASSWORD
UPSTREAM_HTTP_PROXY=http://PROXY_LOGIN:PROXY_PASSWORD@127.0.0.1:HTTP_PORT
```

### 2.4. Создайте `/etc/caddy/Caddyfile`

Откройте конфиг (шаблон: [templates/caddy-https-proxy/Caddyfile](../templates/caddy-https-proxy/Caddyfile)):

```bash
sudo nano /etc/caddy/Caddyfile
```

Вставьте содержимое, заменив `PROXY_IP` (в **двух** местах) на публичный IPv4 этого сервера:

```caddyfile
{
	auto_https disable_redirects
	default_sni PROXY_IP
	admin off
	order forward_proxy before file_server
	log {
		level INFO
	}
}

:443, https://PROXY_IP {
	tls {
		issuer acme {
			disable_http_challenge
			profile shortlived
		}
	}

	forward_proxy {
		basic_auth {$HTTPS_PROXY_USER} {$HTTPS_PROXY_PASS}
		hide_ip
		hide_via
		probe_resistance
		upstream {$UPSTREAM_HTTP_PROXY}
	}

	root * /var/www/decoy
	file_server
}
```

Выставьте права на конфиг:

```bash
sudo chown root:caddy /etc/caddy/Caddyfile
sudo chmod 640 /etc/caddy/Caddyfile
```

> **Четыре важные детали этого `Caddyfile`:**
> 1. **`:443, https://PROXY_IP`** (именно через запятую с `:443`, а не просто `https://PROXY_IP:443`): в HTTP-запросе `CONNECT api.anthropic.com:443` заголовок `Host` содержит целевой сайт, а не `PROXY_IP`. Без `:443` хост-матчер Caddy не пропустит `CONNECT` в `forward_proxy`.
> 2. **`default_sni PROXY_IP`:** по стандарту RFC 6066 клиенты не отправляют SNI при подключении к голому IP-адресу — эта директива гарантирует, что Caddy всегда отдаст нужный IP-сертификат.
> 3. **`auto_https disable_redirects` + `disable_http_challenge` + `profile shortlived`:** порт `80` вообще не слушается и не открывается; Let's Encrypt проверяет сервер по `tls-alpn-01` прямо на порту `443` и выдаёт 6-дневный IP-сертификат, который Caddy затем продлевает автоматически по ACME ARI.
> 4. **`upstream http://...127.0.0.1:HTTP_PORT`:** передача идёт строго внутри оперативной памяти сервера (по `loopback` `127.0.0.1`), в интернет не выходит ни одного незашифрованного байта. Доступ к логам HTTP-запросов не включён (в `journald` попадают только события запуска и продления сертификата), поэтому сканеры не забьют диск.

> **Если у вас есть свой домен** (например, `proxy.example.com`, направленный A-записью на `PROXY_IP`): замените `PROXY_IP` на `proxy.example.com` в двух местах и удалите строчку `profile shortlived` — получите обычный 90-дневный сертификат Let's Encrypt с полноценным SNI.

### 2.5. Создайте `systemd`-юнит `/etc/systemd/system/caddy.service`

Создайте файл юнита (шаблон: [templates/caddy-https-proxy/caddy.service](../templates/caddy-https-proxy/caddy.service)):

```bash
sudo nano /etc/systemd/system/caddy.service
```

```ini
[Unit]
Description=Caddy HTTPS Forward Proxy (probe-resistant)
After=network-online.target xray.service
Wants=network-online.target

[Service]
Type=notify
User=caddy
Group=caddy
Environment=XDG_DATA_HOME=/var/lib/caddy
Environment=XDG_CONFIG_HOME=/var/lib/caddy
EnvironmentFile=/etc/caddy/env
ExecStart=/usr/local/bin/caddy run --config /etc/caddy/Caddyfile --adapter caddyfile
TimeoutStopSec=5s
LimitNOFILE=1048576
MemoryMax=256M
Restart=on-failure
RestartSec=3s

AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadOnlyPaths=/etc/caddy /var/www
ReadWritePaths=/var/lib/caddy

[Install]
WantedBy=multi-user.target
```

> **Важно про безопасность и перезапуск:** в `ExecStart` намеренно **нет** флага `--environ` — с ним Caddy печатает все переменные окружения (включая пароли из `/etc/caddy/env`) в системный журнал `journald`. Так как в `Caddyfile` отключён Admin API (`admin off`), изменения конфига применяются через `sudo systemctl restart caddy.service` (а строчка `After=... xray.service` безвредна и для Варианта 1 с `3proxy`, где `xray.service` отсутствует).

### 2.6. Проверьте конфиг, откройте `443/tcp` и запустите `caddy.service`

```bash
# Проверка синтаксиса Caddyfile (должно вывести Valid configuration):
sudo bash -c 'set -a; source /etc/caddy/env; set +a; /usr/local/bin/caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile'

# Открываем ТОЛЬКО 443/tcp (порт 80 остаётся закрыт):
sudo ufw allow 443/tcp comment 'Caddy HTTPS proxy'

# Запуск:
sudo systemctl daemon-reload
sudo systemctl enable --now caddy.service
sleep 8
sudo systemctl status caddy.service --no-pager
sudo journalctl -u caddy.service -n 25 --no-pager
```

В журнале должна появиться строка:
```text
"msg":"certificate obtained successfully","identifier":"PROXY_IP","issuer":"acme-v02.api.letsencrypt.org-directory"
```

Убедитесь, что слушается только `:443`, а `:80` закрыт:

```bash
ss -tulnp | grep -E ':80 |:443 '
```

---

## Часть 3. Проверка работы, маскировки и клиентов

Выполните **на вашем компьютере** (выключив сторонний VPN).

### 3.1. Проверка выходного IP и валидности сертификата

```bash
# Должен вернуть IP зарубежного сервера (FOREIGN_IP):
curl -fsS --max-time 10 -x "https://HTTPS_PROXY_USER:HTTPS_PROXY_PASS@PROXY_IP:443" https://api64.ipify.org; echo

# Проверка, что сертификат Let's Encrypt проходит проверку без -k:
curl -sv -o /dev/null --max-time 10 -x "https://HTTPS_PROXY_USER:HTTPS_PROXY_PASS@PROXY_IP:443" https://api.ipify.org 2>&1 \
  | grep -E "SSL connection|issuer:|SSL certificate verify|Proxy replied"
```

Ожидается: `SSL connection using TLSv1.3`, `issuer: ... Let's Encrypt`, `SSL certificate verify ok.` и `FOREIGN_IP`.

### 3.2. Проверка защиты от ботов (`probe_resistance`)

```bash
# 1) Обычный HTTPS-заход на IP (как браузер или сканер) — должен вернуть 200 OK с заглушкой:
curl -si --max-time 10 "https://PROXY_IP/"

# 2) Прокси-запрос БЕЗ пароля — НЕ должен возвращать 407 и НЕ должен пускать:
curl -sv --max-time 10 -x "https://PROXY_IP:443" https://api.ipify.org 2>&1 \
  | grep -E "< HTTP/|407|308|Location:"

# 3) Прокси-запрос с НЕВЕРНЫМ паролем — тоже НЕ должен возвращать 407:
curl -sv --max-time 10 -x "https://wrong:wrong@PROXY_IP:443" https://api.ipify.org 2>&1 \
  | grep -E "< HTTP/|407|308|Location:"
```

**Критерий успеха:** вместо `407 Proxy Authentication Required` сервер отвечает обычным `308 Permanent Redirect` → `Location: /` и разрывает соединение, а на обычный заход отдаёт HTML-заглушку `200 OK`.

### 3.3. Проверка CLI-агентов (0 программ на компьютере)

Проверьте разовый запуск `claude`, `codex` или `agy`:

```bash
NO_PROXY="localhost,127.0.0.1" \
HTTP_PROXY="https://HTTPS_PROXY_USER:HTTPS_PROXY_PASS@PROXY_IP:443" \
HTTPS_PROXY="https://HTTPS_PROXY_USER:HTTPS_PROXY_PASS@PROXY_IP:443" \
claude
```

Если всё работает — обновите постоянные алиасы в `~/.zshrc`, `~/.bashrc` или профиле PowerShell по инструкции [docs/04-client-usage.md](04-client-usage.md), заменив `http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT` на `https://HTTPS_PROXY_USER:HTTPS_PROXY_PASS@PROXY_IP:443`.

---

## Часть 4. Важные нюансы, закрытие старых портов и откат

### Про браузерные расширения и `probe_resistance`
- CLI-инструменты (`curl`, `claude` / Node.js, `codex` / Rust, `agy`) отправляют заголовок `Proxy-Authorization` сразу в первом `CONNECT`-запросе и работают с `probe_resistance` напрямую.
- Некоторые расширения браузера (например, **FoxyProxy**) по умолчанию ждут от сервера код `407` перед отправкой логина/пароля и с `probe_resistance` могут не авторизоваться. В этом случае для браузера можно оставить `SOCKS5` на отдельном порту либо использовать опциональный секретный домен `probe_resistance <random>.example.invalid` (см. документацию `caddyserver/forwardproxy`).

### *(Опционально)* Закрытие старых открытых портов после обкатки
После 4–7 дней работы (когда убедитесь, что автопродление 6-дневного сертификата прошло успешно и все ваши программы работают через `https://...:443`) можно закрыть наружный доступ к `HTTP_PORT` и `SOCKS_PORT` в `ufw` на входном сервере:

```bash
sudo ufw status numbered
# Удалите правила для HTTP_PORT и SOCKS_PORT (по их номерам):
# sudo ufw delete <НОМЕР_ПРАВИЛА>
```

`Caddy` продолжит общаться с `Xray`/`3proxy` локально через `127.0.0.1:HTTP_PORT` (трафик `lo` в `ufw` разрешён), а снаружи останутся открыты только **`443/tcp`** и ваш нестандартный порт **SSH**.

### Быстрый откат (Rollback — 15 секунд)

Так как `Xray` / `3proxy` и зарубежный сервер вообще не изменялись, откат полностью чистый:

```bash
sudo systemctl disable --now caddy.service
sudo ufw delete allow 443/tcp
sudo rm -f /etc/systemd/system/caddy.service /usr/local/bin/caddy
sudo rm -rf /etc/caddy /var/www/decoy /var/lib/caddy
sudo systemctl daemon-reload
```
