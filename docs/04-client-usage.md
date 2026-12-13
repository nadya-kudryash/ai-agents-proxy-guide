# Шаг 3. Использование прокси и настройка алиасов (Linux, macOS, Windows)

Этот гайд подходит для **обоих вариантов** (и для прямого прокси, и для российского моста).  
Подставляйте:
- `PROXY_IP` — IP зарубежного VPS (для Варианта 1) **или** IP российского моста (для Варианта 2).
- `HTTP_PORT` / `SOCKS_PORT` — ваши порты прокси.
- `PROXY_LOGIN` и `PROXY_PASSWORD` — ваш логин и пароль прокси.

> **Если вы дополнительно настроили скрытый HTTPS-прокси на порту `443` ([docs/08-https-proxy.md](08-https-proxy.md)):**  
> Во всех командах и алиасах ниже просто замените `http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT` на `https://HTTPS_PROXY_USER:HTTPS_PROXY_PASS@PROXY_IP:443` (переменные `HTTP_PROXY` и `HTTPS_PROXY` остаются прежними, дополнительные программы на компьютер ставить не нужно).

---

## 1. Разовый запуск в терминале (без сохранения)

### Linux / macOS
```bash
HTTP_PROXY="http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT" \
HTTPS_PROXY="http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT" \
NO_PROXY="localhost,127.0.0.1" \
claude
```
*(Вместо `claude` можно указать `codex`, `agy` или любую другую CLI-программу. Переменные действуют только на этот запуск.)*

### Windows (PowerShell)
```powershell
$env:HTTP_PROXY  = "http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT"
$env:HTTPS_PROXY = "http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT"
$env:NO_PROXY    = "localhost,127.0.0.1"
claude
```
*(В PowerShell переменные действуют до закрытия текущего окна терминала.)*

> **Зачем нужен `NO_PROXY`?**  
> Чтобы локальные адреса (`localhost`, `127.0.0.1`) и нужные вам внутренние/российские домены (например, `NO_PROXY="localhost,127.0.0.1,.mycompany.ru"`) ходили **напрямую**, минуя прокси.

---

## 2. Постоянные алиасы на Linux и macOS

### Шаг 2.1. Узнайте, какая у вас оболочка (shell)

Выполните в терминале:

```bash
echo $SHELL
```

В зависимости от вывода выберите нужный файл настроек:
- Если вывело **`.../zsh`** (по умолчанию на современных macOS и часто на Linux) → ваш файл **`~/.zshrc`**
- Если вывело **`.../bash`** на **Linux** → ваш файл **`~/.bashrc`**
- Если вывело **`.../bash`** на **macOS** → обычно **`~/.bash_profile`**, но иногда используется **`~/.bashrc`** (проверить, какой файл у вас уже есть: `ls -la ~/.bash_profile ~/.bashrc`)

### Шаг 2.2. Добавьте алиасы в выбранный файл

Откройте ваш файл (например, для `zsh` это `~/.zshrc`, для `bash` на Linux — `~/.bashrc`):

```bash
nano ~/.zshrc   # или nano ~/.bashrc / nano ~/.bash_profile
```

Добавьте в самый конец:

```bash
alias claude='NO_PROXY="localhost,127.0.0.1" HTTP_PROXY="http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT" HTTPS_PROXY="http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT" claude'
alias codex='NO_PROXY="localhost,127.0.0.1" HTTP_PROXY="http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT" HTTPS_PROXY="http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT" codex'
alias agy='NO_PROXY="localhost,127.0.0.1" HTTP_PROXY="http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT" HTTPS_PROXY="http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT" agy'
```

Сохраните (`Ctrl + O`, `Enter`, `Ctrl + X`) и примените изменения (укажите тот же файл, который правили):

```bash
source ~/.zshrc   # или source ~/.bashrc / source ~/.bash_profile
```

### Проверка и удаление (Linux / macOS)
- Проверить алиас:
  ```bash
  alias claude
  ```
- Удалить алиас: уберите строку из вашего файла (`~/.zshrc` / `~/.bashrc` / `~/.bash_profile`) и откройте новый терминал (либо выполните `unalias claude`).

---

## 3. Постоянные алиасы на Windows 10 / 11

На Windows обычный `Set-Alias` в PowerShell не умеет задавать переменные окружения перед запуском программы, поэтому вместо алиасов используют **функции в профиле PowerShell** (работает абсолютно так же удобно — вы просто пишете `claude` или `codex`).

### Способ А: PowerShell (рекомендуемый)

1. Откройте **PowerShell** и проверьте, создан ли файл профиля (если нет — команда создаст его):
   ```powershell
   if (!(Test-Path -Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force }
   notepad $PROFILE
   ```
2. В открывшемся «Блокноте» добавьте функции (и замените плейсхолдеры на свои данные):
   ```powershell
   function claude-proxy {
       $oldHttp  = $env:HTTP_PROXY
       $oldHttps = $env:HTTPS_PROXY
       $oldNo    = $env:NO_PROXY
       try {
           $env:HTTP_PROXY  = "http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT"
           $env:HTTPS_PROXY = "http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT"
           $env:NO_PROXY    = "localhost,127.0.0.1"
           claude @args
       } finally {
           $env:HTTP_PROXY  = $oldHttp
           $env:HTTPS_PROXY = $oldHttps
           $env:NO_PROXY    = $oldNo
       }
   }

   function codex-proxy {
       $oldHttp  = $env:HTTP_PROXY
       $oldHttps = $env:HTTPS_PROXY
       $oldNo    = $env:NO_PROXY
       try {
           $env:HTTP_PROXY  = "http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT"
           $env:HTTPS_PROXY = "http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT"
           $env:NO_PROXY    = "localhost,127.0.0.1"
           codex @args
       } finally {
           $env:HTTP_PROXY  = $oldHttp
           $env:HTTPS_PROXY = $oldHttps
           $env:NO_PROXY    = $oldNo
       }
   }
   function agy-proxy {
       $oldHttp  = $env:HTTP_PROXY
       $oldHttps = $env:HTTPS_PROXY
       $oldNo    = $env:NO_PROXY
       try {
           $env:HTTP_PROXY  = "http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT"
           $env:HTTPS_PROXY = "http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT"
           $env:NO_PROXY    = "localhost,127.0.0.1"
           agy @args
       } finally {
           $env:HTTP_PROXY  = $oldHttp
           $env:HTTPS_PROXY = $oldHttps
           $env:NO_PROXY    = $oldNo
       }
   }
   ```
   *(Блок `try / finally` аккуратно возвращает переменные окружения назад после выхода из программы, чтобы прокси не мешал другим командам.)*
3. Сохраните файл и перезапустите PowerShell (или выполните `. $PROFILE`).
4. Если PowerShell напишет ошибку о политике выполнения скриптов, разрешите запуск локальных профилей один раз:
   ```powershell
   Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
   ```
5. Теперь запускайте:
   ```powershell
   claude-proxy
   codex-proxy
   agy-proxy
   ```

**Удаление:** откройте `notepad $PROFILE`, удалите функции и перезапустите PowerShell.

### Способ Б: Обычная командная строка (`cmd.exe`) через `.bat`

Если вы пользуетесь `cmd.exe`, создайте файл `claude-proxy.bat` в любой папке, добавленной в `PATH` (например, `C:\Users\ВАШЕ_ИМЯ\bin\claude-proxy.bat`):

```bat
@echo off
setlocal
set HTTP_PROXY=http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT
set HTTPS_PROXY=http://PROXY_LOGIN:PROXY_PASSWORD@PROXY_IP:HTTP_PORT
set NO_PROXY=localhost,127.0.0.1
claude %*
endlocal
```

---

## 4. Использование прокси в браузере

Удобнее всего не менять системный прокси, а поставить расширение вроде **FoxyProxy** или **SwitchyOmega** (Chrome / Firefox / Edge):
- **Тип:** `HTTP` или `SOCKS5`
- **Сервер:** `PROXY_IP`
- **Порт:** `HTTP_PORT` (для HTTP) или `SOCKS_PORT` (для SOCKS5)
- **Логин / Пароль:** `PROXY_LOGIN` / `PROXY_PASSWORD`
