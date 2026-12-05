# Шаг 1. Базовая настройка и защита VPS с нуля (Ubuntu 22.04 / 24.04)

Эта инструкция подходит **и для зарубежного, и для российского сервера**. Проделайте её на каждом новом VPS перед установкой прокси.

### Что получится в итоге
- Система обновлена и сама получает патчи безопасности.
- Работаете под отдельным пользователем с правами `sudo`, а вход под `root` полностью закрыт.
- SSH перенесён с порта `22` на нестандартный порт (боты перестают стучаться).
- Включён фаервол `ufw` (закрыто всё, кроме нужных портов) и `fail2ban` (автобан за подбор паролей).
- Включён `TCP BBR` (ускоряет и стабилизирует работу прокси).

> **Обозначения в командах:**
> - `SERVER_IP` — IP-адрес вашего VPS (выдаёт хостер).
> - `USERNAME` — имя нового пользователя, которое вы придумаете (например, `myuser`).
> - `SSH_PORT` — случайный порт от `20000` до `60000` (например, `22841`). Запишите его!

---

## 1. Создайте SSH-ключ на своём компьютере

SSH-ключ — это пара файлов: **приватный** (хранится только у вас на компьютере, никому не показывайте) и **публичный** (`.pub`, его кладём на сервер). С ключом можно входить без пароля и не бояться подбора.

Выполните на **своём компьютере** (одинаково работает в терминале Linux, macOS и в PowerShell на Windows 10/11):

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_vps -C "my-vps"
```

Когда спросит `passphrase`, можно нажать `Enter` дважды (без пароля на сам ключ) или задать дополнительный пароль на ключ.

Посмотрите и скопируйте **публичный ключ** (он начинается с `ssh-ed25519 ...`):

- **Linux / macOS:**
  ```bash
  cat ~/.ssh/id_ed25519_vps.pub
  ```
- **Windows (PowerShell):**
  ```powershell
  Get-Content $HOME\.ssh\id_ed25519_vps.pub
  ```

---

## 2. Первый вход на сервер под `root`

Подключитесь к серверу с паролем, который прислал хостер:

```bash
ssh root@SERVER_IP
```

Если спросит `Are you sure you want to continue connecting (yes/no)?` — введите `yes` и нажмите `Enter`.

---

## 3. Обновление системы и включение TCP BBR

Выполните на сервере (можно копировать блоками):

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get -o DPkg::Lock::Timeout=120 update
apt-get -o DPkg::Lock::Timeout=120 upgrade -y
apt-get -o DPkg::Lock::Timeout=120 install -y ufw fail2ban unattended-upgrades curl jq
```

Включите автообновления безопасности:

```bash
cat <<'EOF' > /etc/apt/apt.conf.d/20auto-upgrades
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
EOF
```

Включите **TCP BBR** (алгоритм ускорения сетевых соединений):

```bash
cat <<'EOF' > /etc/sysctl.d/99-bbr.conf
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
EOF
sysctl --system
```

---

## 4. Создание отдельного пользователя и добавление ключа

Замените `USERNAME` на придуманное имя (например, `myuser`):

```bash
adduser --disabled-password --gecos "" USERNAME
usermod -aG sudo USERNAME
passwd USERNAME
```

Придумайте и введите **сложный пароль** для нового пользователя (он понадобится для команды `sudo` и как запасной способ входа).

Добавьте ваш публичный SSH-ключ (скопированный на шаге 1):

```bash
mkdir -p /home/USERNAME/.ssh
echo "ВСТАВЬТЕ_СЮДА_ПУБЛИЧНЫЙ_КЛЮЧ" > /home/USERNAME/.ssh/authorized_keys
chown -R USERNAME:USERNAME /home/USERNAME/.ssh
chmod 700 /home/USERNAME/.ssh
chmod 600 /home/USERNAME/.ssh/authorized_keys
```

---

## 5. Настройка фаервола (`ufw`), смена порта SSH и `fail2ban`

> **Важно:** сначала открываем новый порт в фаерволе, и только потом перезапускаем SSH — иначе можно заблокировать себе доступ!

### 5.1. Включаем фаервол (`ufw`)

Замените `SSH_PORT` на ваш порт (например, `22841`):

```bash
ufw default deny incoming
ufw default allow outgoing
ufw allow SSH_PORT/tcp comment 'SSH custom port'
ufw --force enable
ufw status verbose
```

### 5.2. Переносим SSH и отключаем вход под `root`

Создайте файл `/etc/ssh/sshd_config.d/01-hardening.conf` (префикс `01-` важен, чтобы перекрыть настройки облачного провайдера из `50-cloud-init.conf`):

```bash
cat <<'EOF' > /etc/ssh/sshd_config.d/01-hardening.conf
Port SSH_PORT
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication yes
KbdInteractiveAuthentication no
X11Forwarding no
MaxAuthTries 4
AllowUsers USERNAME
EOF
```

*(Замените `SSH_PORT` и `USERNAME` на ваши реальные значения!)*

Проверьте, что в конфиге нет опечаток:

```bash
sshd -t
```

Если команда ничего не вывела — всё отлично. Теперь примените настройки:

- **На Ubuntu 24.04** (в ней по умолчанию включён `ssh.socket`, который держит порт 22):
  ```bash
  systemctl disable --now ssh.socket || true
  systemctl enable ssh.service
  systemctl restart ssh.service
  ```
- **На Ubuntu 22.04:**
  ```bash
  systemctl restart ssh
  ```

Убедитесь, что SSH слушает ваш новый порт:

```bash
ss -tlnp | grep SSH_PORT
```

### 5.3. Настраиваем `fail2ban`

`fail2ban` автоматически банит IP-адрес на 1 час после 5 неудачных попыток входа.

- **Для Ubuntu 24.04** (`backend = systemd`):
  ```bash
  cat <<'EOF' > /etc/fail2ban/jail.local
  [DEFAULT]
  bantime = 1h
  findtime = 10m
  maxretry = 5
  backend = systemd

  [sshd]
  enabled = true
  port = SSH_PORT
  EOF
  ```
- **Для Ubuntu 22.04** (`backend = auto`):
  ```bash
  cat <<'EOF' > /etc/fail2ban/jail.local
  [DEFAULT]
  bantime = 1h
  findtime = 10m
  maxretry = 5
  backend = auto

  [sshd]
  enabled = true
  port = SSH_PORT
  EOF
  ```

Запустите `fail2ban` и проверьте статус:

```bash
systemctl enable --now fail2ban
systemctl restart fail2ban
fail2ban-client status sshd
```

---

## 6. Проверка входа (НЕ закрывайте текущее окно!)

Откройте **новое** окно терминала на своём компьютере и попробуйте войти под новым пользователем на новом порту:

```bash
ssh -i ~/.ssh/id_ed25519_vps -p SSH_PORT USERNAME@SERVER_IP
```

Проверьте права `sudo`:

```bash
sudo whoami
```

Должно вывести `root`. Только после этого можно закрыть старую `root`-сессию (`exit`).

### *(Опционально, рекомендуется после обкатки)* Отключить вход по паролю
Когда убедитесь, что вход по SSH-ключу стабильно работает, можно полностью отключить вход по паролю (останется только ключ):

```bash
sudo sed -i 's/PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config.d/01-hardening.conf
sudo systemctl reload ssh
```

---

## 7. Установка Docker (нужно для зарубежного VPS)

Если на этом сервере вы планируете запускать прокси в Docker (`3proxy` или `xray-reality`), установите Docker официальным скриптом:

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
```

Выйдите и зайдите по SSH заново (`exit`), чтобы группа `docker` применилась, затем проверьте:

```bash
docker --version
docker compose version
```

---

**Готово!** Сервер защищён. Переходите к выбору прокси:
- 👉 [Вариант 1: Прямой прокси (1 сервер)](02-direct-proxy.md)
- 👉 [Вариант 2: Каскадный мост РФ → Зарубеж (2 сервера)](03-cascade-bridge.md)
