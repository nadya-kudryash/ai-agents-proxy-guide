# Частые проблемы и их решения (Troubleshooting)

Собраны реальные грабли, с которыми чаще всего сталкиваются при настройке прокси и VPS.

---

## 1. Проверка прокси без пароля возвращает `000` вместо `407`

Если выполнить:
```bash
curl -s -o /dev/null -w "%{http_code}\n" -x "http://PROXY_IP:HTTP_PORT" https://api.ipify.org
```
и увидеть `000` — **это нормально, прокси закрыт!**  
Для `https://` `curl` сначала открывает туннель командой `CONNECT`, прокси отвечает `407 Proxy Authentication Required` и обрывает соединение, поэтому `%{http_code}` (код конечного сайта) остаётся `000`.

Чтобы увидеть именно `407` от самого прокси, используйте `%{http_connect}`:
```bash
curl -s -o /dev/null -w "%{http_connect}\n" -x "http://PROXY_IP:HTTP_PORT" https://api.ipify.org
```

---

## 2. В `curl` с SOCKS5 сайты не резолвятся — используйте `socks5h://`

- `socks5://` — DNS-запрос идёт с **вашего компьютера** (провайдер может его заблокировать или подменить).
- `socks5h://` — DNS-запрос идёт **через прокси** (буква `h` = hostname). Всегда используйте `socks5h://`.

---

## 3. В Ubuntu 24.04 поменяли порт SSH, а он всё равно слушает порт `22`

В Ubuntu 24.04 по умолчанию работает systemd-сокет `ssh.socket`, который игнорирует `Port` из `sshd_config`. Решение:
```bash
sudo systemctl disable --now ssh.socket
sudo systemctl enable --now ssh.service
sudo systemctl restart ssh.service
ss -tlnp | grep sshd
```

Также убедитесь, что ваш файл настроек называется `01-hardening.conf` (а не `99-...`), чтобы он перекрывал облачный `50-cloud-init.conf`.

---

## 4. `fail2ban` не запускается на Ubuntu 24.04 или 22.04

- На **Ubuntu 24.04** в `/etc/fail2ban/jail.local` обязательно должно быть `backend = systemd` (иначе он ищет отсутствующий `/var/log/auth.log`).
- На **Ubuntu 22.04** наоборот используйте `backend = auto` (использует `/var/log/auth.log` и `pyinotify`).

Проверить состояние:
```bash
sudo fail2ban-client status sshd
```

---

## 5. Ошибка `Could not get lock /var/lib/dpkg/lock-frontend` на свежем VPS

На только что созданном сервере в первые 1–2 минуты работает фоновое автообновление системы. Просто добавляйте к `apt-get` флаг ожидания блокировки:
```bash
sudo apt-get -o DPkg::Lock::Timeout=120 update
```

---

## 6. Через открытый HTTP/SOCKS5 на российском мосте работают обычные сайты, но не открываются отдельные заблокированные ресурсы

Некоторые провайдеры (DPI / ТСПУ) анализируют **незашифрованный** SOCKS5/HTTP трафик даже на первом плече (до российского VPS): видя внутри открытого запроса заблокированный домен или IP, DPI может молча сбрасывать пакет.

**Как решить:** добавить шифрование и на первое плечо (например, входной `VLESS + Reality` на российском VPS и клиент `Happ` / `Hiddify` / `v2rayN` / `Nekoray` на устройстве).

---

## 7. Ошибка `open /etc/xray/config.json: permission denied` в Docker-контейнере Xray

Официальный образ `ghcr.io/xtls/xray-core:latest` запускается от непривилегированного пользователя внутри контейнера. Если выставить на `config.json` права `600` (только для владельца на хосте), Xray внутри контейнера не сможет его прочитать.

**Решение:** закройте саму папку правами `700` (чужие пользователи на хосте не смогут в неё зайти), а файлу конфига дайте `644`:
```bash
chmod 700 ~/xray-reality-v6
chmod 644 ~/xray-reality-v6/config.json
```

---

## 8. В режиме `network_mode: host` (IPv6-канал) сайты видят IPv6 вместо IPv4

Когда контейнер Xray на зарубежном VPS запущен с `network_mode: host` (чтобы принимать IPv6), без явного ограничения исходящие запросы к dual-stack сайтам тоже уходят по IPv6 — из-за этого AI-сервисы и сайты за Cloudflare могут чаще показывать капчи или `403`.

**Решение:** в `outbounds` (`freedom`) на зарубежном сервере укажите `"streamSettings": { "sockopt": { "domainStrategy": "ForceIPv4" } }` и проверьте выход через dual-stack эндпоинт:
```bash
curl -x "http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT" https://api64.ipify.org
```
Команда должна вернуть именно **IPv4** вашего зарубежного сервера.

---

## 9. Полезные команды для диагностики

```bash
# Проверить, какие порты открыты в фаерволе:
sudo ufw status numbered

# Проверить, какие процессы реально слушают порты:
sudo ss -tlnp

# Логи Xray (на российском VPS):
sudo journalctl -u xray -n 30 --no-pager

# Логи Docker-контейнеров (на зарубежном VPS):
docker logs --tail 30 xray-reality
docker logs --tail 30 xray-reality-v6
docker logs --tail 30 3proxy-http
docker logs --tail 30 3proxy-socks5
```
