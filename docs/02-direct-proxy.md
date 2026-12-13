# Шаг 2А (Вариант 1). Прямой HTTP и SOCKS5 прокси на зарубежном VPS

```text
[Ваш компьютер / Телефон]
        │  HTTP или SOCKS5 (логин + пароль)
        ▼
[Зарубежный VPS (3proxy в Docker)] ──► Интернет
```

**Когда подходит:** ваш интернет-провайдер нормально соединяется с зарубежным VPS напрямую.  
*(Если на мобильном интернете или Wi-Fi прямой доступ к зарубежному серверу не работает — используйте [Вариант 2: Каскадный мост](03-cascade-bridge.md).)*

### Что понадобится
- Зарубежный VPS, настроенный по [Шагу 1](01-server-hardening.md) (с установленным Docker).
- Два случайных свободных порта из диапазона `20000–60000` — обозначим их как `HTTP_PORT` (например, `31001`) и `SOCKS_PORT` (например, `31002`). **Не используйте `3128`, `1080`, `8080`.**
- Придуманный логин и сложный пароль (используйте только латинские буквы и цифры — так их не придётся кодировать в URL).

---

## 1. Создайте папку и файлы конфигурации

Подключитесь к зарубежному серверу и создайте папку:

```bash
mkdir -p ~/3proxy
cd ~/3proxy
```

Создайте файл `.env` с вашими портами, логином и паролем (шаблон также лежит в [templates/3proxy/.env.example](../templates/3proxy/.env.example)):

```bash
nano .env
```

Вставьте и замените значения на свои:

```env
HTTP_PORT=31001
SOCKS_PORT=31002
PROXY_LOGIN=myproxyuser
PROXY_PASSWORD=CHANGE_ME_TO_STRONG_20_CHAR_PASS
```
*(Подставьте свои случайные номера портов вместо `31001` / `31002`.)*

Сохраните файл в `nano`: нажмите `Ctrl + O`, затем `Enter`, затем `Ctrl + X`.  
Закройте права на файл, чтобы его не могли читать другие пользователи системы:

```bash
chmod 600 .env
```

Теперь создайте `docker-compose.yml` (шаблон: [templates/3proxy/docker-compose.yml](../templates/3proxy/docker-compose.yml)):

```bash
nano docker-compose.yml
```

Содержимое файла:

```yaml
services:
  3proxy-http:
    image: tarampampam/3proxy:2
    container_name: 3proxy-http
    restart: unless-stopped
    ports:
      - "${HTTP_PORT}:3128/tcp"
    environment:
      PROXY_LOGIN: ${PROXY_LOGIN}
      PROXY_PASSWORD: ${PROXY_PASSWORD}
    command: ["proxy", "-p3128"]

  3proxy-socks5:
    image: tarampampam/3proxy:2
    container_name: 3proxy-socks5
    restart: unless-stopped
    ports:
      - "${SOCKS_PORT}:1080/tcp"
    environment:
      PROXY_LOGIN: ${PROXY_LOGIN}
      PROXY_PASSWORD: ${PROXY_PASSWORD}
    command: ["socks", "-p1080"]
```

---

## 2. Запустите контейнеры

```bash
docker compose up -d
```

Проверьте, что оба контейнера запущены (`Up`):

```bash
docker ps
```

При необходимости посмотреть логи:

```bash
docker logs --tail 20 3proxy-http
docker logs --tail 20 3proxy-socks5
```

---

## 3. Откройте порты в фаерволе (`ufw`)

Если на сервере включён `ufw` (из Шага 1), откройте только два ваших порта:

```bash
sudo ufw allow HTTP_PORT/tcp comment '3proxy HTTP'
sudo ufw allow SOCKS_PORT/tcp comment '3proxy SOCKS5'
sudo ufw status
```

*(Замените `HTTP_PORT` и `SOCKS_PORT` на ваши порты из `.env`.)*

---

## 4. Проверка работы и безопасности

### 4.1. Проверка прямо на сервере

```bash
# HTTP-прокси
curl -x "http://PROXY_LOGIN:PROXY_PASSWORD@127.0.0.1:HTTP_PORT" https://api.ipify.org

# SOCKS5-прокси (обратите внимание на socks5h — DNS-запросы тоже идут через прокси)
curl -x "socks5h://PROXY_LOGIN:PROXY_PASSWORD@127.0.0.1:SOCKS_PORT" https://api.ipify.org
```

Обе команды должны вывести **IP вашего зарубежного сервера**.

### 4.2. Проверка с вашего компьютера

Выключите VPN (если был включён) и выполните на локальном компьютере:

```bash
# HTTP-прокси
curl -x "http://PROXY_LOGIN:PROXY_PASSWORD@FOREIGN_IP:HTTP_PORT" https://api.ipify.org

# SOCKS5-прокси
curl -x "socks5h://PROXY_LOGIN:PROXY_PASSWORD@FOREIGN_IP:SOCKS_PORT" https://api.ipify.org
```

Должен вернуться `FOREIGN_IP`.

### 4.3. Обязательная проверка защиты (без пароля НЕ должно пускать!)

```bash
# HTTP без пароля должен вернуть код 407 (Proxy Authentication Required)
curl -s -o /dev/null -w "%{http_connect}\n" -x "http://FOREIGN_IP:HTTP_PORT" https://api.ipify.org

# SOCKS5 без пароля должен завершиться с ошибкой (не вернуть IP)
curl -x "socks5h://FOREIGN_IP:SOCKS_PORT" https://api.ipify.org
```

Если HTTP вернул `407`, а SOCKS5 выдал ошибку авторизации — прокси защищён от ботов.

> [!WARNING]
> **Важно про безопасность:** между вашим компьютером и зарубежным VPS логин и пароль от HTTP/SOCKS5-прокси передаются без дополнительного шифрования. Для домашнего и мобильного интернета это нормально, но **не используйте этот прокси в открытых публичных Wi-Fi сетях** (кафе, аэропорты, отели, ТЦ, коворкинги, метро/поезда) — злоумышленник в той же сети может перехватить логин и пароль прокси.
>
> Если нужна работа из публичных Wi-Fi с шифрованием первого плеча (и без клиентских программ) — добавьте скрытый HTTPS-прокси на порту `443` 👉 [docs/08-https-proxy.md](08-https-proxy.md).

---

**Дальше:** настройте удобный запуск CLI-утилит и алиасы на вашем компьютере 👉 [docs/04-client-usage.md](04-client-usage.md).
