# Бонус. Удобный SSH-доступ и `ProxyJump` (Linux, macOS, Windows)

Если у вас два сервера (российский мост и зарубежный VPS), каждый раз вводить длинную команду с ключами и портами неудобно — а с мобильного интернета зарубежный сервер напрямую может вообще не открываться.

Файл `~/.ssh/config` решает обе проблемы: вы будете заходить короткими командами `ssh ru-bridge` и `ssh foreign-vps` без пароля, а подключение к зарубежному серверу будет автоматически «прыгать» через российский мост (`ProxyJump`).

---

## Где находится файл конфига

- **Linux / macOS:** `~/.ssh/config`
- **Windows 10/11:** `C:\Users\ВАШЕ_ИМЯ\.ssh\config` *(OpenSSH уже встроен в Windows 10/11)*

---

## 1. Скопируйте ваш SSH-ключ на оба сервера

Если вы уже добавили один и тот же публичный ключ (`~/.ssh/id_ed25519_vps.pub`) на оба сервера на [Шаге 1](01-server-hardening.md) — этот пункт можно пропустить.

Если ключ есть только на российском сервере, скопируйте его на зарубежный (подключитесь на зарубежный и добавьте строку из `~/.ssh/id_ed25519_vps.pub` в `~/.ssh/authorized_keys`).

---

## 2. Создайте `~/.ssh/config`

- **Linux / macOS:**
  ```bash
  nano ~/.ssh/config
  ```
- **Windows (PowerShell):**
  ```powershell
  notepad $HOME\.ssh\config
  ```

Вставьте содержимое (замените значения в `ЗАГЛАВНЫМИ_БУКВАМИ` на ваши):

```sshconfig
Host ru-bridge
    HostName RU_IP
    Port RU_SSH_PORT
    User USERNAME
    IdentityFile ~/.ssh/id_ed25519_vps
    IdentitiesOnly yes
    ServerAliveInterval 30
    ServerAliveCountMax 3

Host foreign-vps
    HostName FOREIGN_IP
    Port FOREIGN_SSH_PORT
    User USERNAME
    IdentityFile ~/.ssh/id_ed25519_vps
    IdentitiesOnly yes
    ProxyJump ru-bridge
    ServerAliveInterval 30
    ServerAliveCountMax 3
```

*(Если у вас только один зарубежный сервер без моста — оставьте только блок `Host foreign-vps` и уберите строчку `ProxyJump ru-bridge`.)*

На **Linux / macOS** обязательно выставите правильные права:

```bash
chmod 600 ~/.ssh/config ~/.ssh/id_ed25519_vps
```

---

## 3. Проверка

Теперь на **любой ОС (Linux, macOS, Windows)** достаточно написать:

```bash
ssh ru-bridge      # вход на российский мост
ssh foreign-vps    # вход на зарубежный сервер через российский мост
```

`ServerAliveInterval 30` каждые 30 секунд отправляет «пинг» внутри SSH, чтобы соединение не обрывалось на мобильном интернете.

---

## Запасная команда (если нужно подключиться без `~/.ssh/config`)

```bash
ssh -i ~/.ssh/id_ed25519_vps \
  -o "ProxyCommand=ssh -i ~/.ssh/id_ed25519_vps -p RU_SSH_PORT -W %h:%p USERNAME@RU_IP" \
  -p FOREIGN_SSH_PORT USERNAME@FOREIGN_IP
```
