# Конфигурация виртуальной машины devops-vm

Документ описывает, как с нуля (со снимка `01-clean-install`) восстановить конфигурацию сервера.
Команды с пометкой **[VM]** выполняются на сервере, **[Хост]** — на рабочей станции (Windows 10, Git Bash).

## 1. Параметры машины

| Параметр | Значение |
|---|---|
| Гипервизор | Oracle VirtualBox 7.1.8 |
| Имя ВМ / имя узла | `devops-vm` (FQDN `devops-vm.devops.local`) |
| Гостевая ОС | Ubuntu Server 24.04 LTS (64-bit), образ `ubuntu-24.04-server-cloudimg-amd64` |
| Оперативная память | 2048 МБ |
| Процессор | 2 ядра |
| Диск | 25 ГБ, VDI, динамически расширяемый (`devops-vm.vdi`) |
| Часовой пояс | Europe/Moscow |

Особенность установки: вместо интерактивного установщика использован официальный cloud-образ Ubuntu Server 24.04
и cloud-init (NoCloud, ISO `seed.iso` с `user-data`/`meta-data`/`network-config`). Через cloud-init заданы
имя узла `devops-vm`, пользователь `student` (группа `sudo`) с паролем и DHCP на обоих адаптерах.
После первой загрузки cloud-init отключён (`/etc/cloud/cloud-init.disabled`), ISO извлечён.

Создание ВМ (**[Хост]**, PowerShell/Git Bash, `VBoxManage`):

```bash
VBoxManage createvm --name devops-vm --ostype Ubuntu_64 --register
VBoxManage modifyvm devops-vm --memory 2048 --cpus 2 --nic1 nat --nic2 hostonly \
  --hostonlyadapter2 "VirtualBox Host-Only Ethernet Adapter" --natpf1 "ssh,tcp,127.0.0.1,2222,,22"
VBoxManage clonemedium disk noble.vmdk devops-vm.vdi --format VDI
VBoxManage modifymedium disk devops-vm.vdi --resize 25600
VBoxManage storagectl devops-vm --name SATA --add sata --controller IntelAhci --portcount 2
VBoxManage storageattach devops-vm --storagectl SATA --port 0 --device 0 --type hdd --medium devops-vm.vdi
VBoxManage storageattach devops-vm --storagectl SATA --port 1 --device 0 --type dvddrive --medium seed.iso
VBoxManage startvm devops-vm --type headless
```

Первичная настройка (**[VM]**): `sudo apt update && sudo apt upgrade -y`, `sudo timedatectl set-timezone Europe/Moscow`.

## 2. Сетевые интерфейсы

| Адаптер | Тип VirtualBox | Интерфейс | Адрес | Назначение |
|---|---|---|---|---|
| 1 | NAT | `enp0s3` | `10.0.2.15/24` (DHCP VirtualBox) | доступ в Интернет (apt), SSH через проброс порта |
| 2 | Host-only (`VirtualBox Host-Only Ethernet Adapter`, хост `192.168.56.1`) | `enp0s8` | `192.168.56.101/24` (DHCP `192.168.56.100`) | прямой доступ с хоста: веб-сервер, `devops.local` |

На хосте в `C:\Windows\System32\drivers\etc\hosts` добавлена строка `192.168.56.101 devops.local`
(после этого `ipconfig /flushdns`).

На сервере в `/etc/hosts`: `127.0.1.1 devops-vm.devops.local devops-vm` (в cloud-образе строки `127.0.1.1` не было —
она добавлена, а не заменена через `sed`), `hostname -f` → `devops-vm.devops.local`.

## 3. Правило проброса портов

| Имя | Протокол | Адрес хоста | Порт хоста | Адрес гостя | Порт гостя |
|---|---|---|---|---|---|
| `ssh` | TCP | 127.0.0.1 | 2222 | — | **2222** (до усиления защиты SSH — 22) |

```bash
VBoxManage controlvm devops-vm natpf1 delete ssh
VBoxManage controlvm devops-vm natpf1 "ssh,tcp,127.0.0.1,2222,,2222"
```

## 4. Учётные записи

| Имя | UID | Группы | Аутентификация по SSH |
|---|---|---|---|
| `student` | 1000 | student, adm, sudo | запрещена (`AllowUsers devops`); вход только с консоли ВМ по паролю |
| `devops` | 1001 | devops, sudo, users (с ПР № 7 — также docker) | только по ключу `~/.ssh/devops_vm` (ed25519); пароль нужен для `sudo` |
| `root` | 0 | — | вход запрещён (`PermitRootLogin no`, `disable_root`) |

Пароли `student` и `devops` хранятся вне репозитория.

```bash
# [VM]
sudo adduser devops            # задать пароль
sudo usermod -aG sudo devops
# [Хост]
ssh-keygen -t ed25519 -C "devops-vm-key" -f ~/.ssh/devops_vm
ssh-copy-id -i ~/.ssh/devops_vm.pub -p 2222 devops@127.0.0.1
```

Права на сервере: `~/.ssh` — 700, `~/.ssh/authorized_keys` — 600.

`~/.ssh/config` на хосте:

```
Host devops
    HostName 127.0.0.1
    Port 2222
    User devops
    IdentityFile ~/.ssh/devops_vm
    IdentitiesOnly yes
```

## 5. Служба SSH

Основной файл `/etc/ssh/sshd_config` не изменяется (копия — `/etc/ssh/sshd_config.backup`).
Изменения — в `/etc/ssh/sshd_config.d/99-hardening.conf`:

```
Port 2222

PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
MaxAuthTries 3
LoginGraceTime 30

AllowUsers devops

X11Forwarding no
ClientAliveInterval 300
ClientAliveCountMax 2
```

**Важно:** в `/etc/ssh/sshd_config.d/50-cloud-init.conf` строка `PasswordAuthentication yes` закомментирована
(иначе она, как первая встреченная, переопределяет значение из `99-hardening.conf`):

```bash
sudo sed -i 's/^PasswordAuthentication yes/#PasswordAuthentication yes/' /etc/ssh/sshd_config.d/50-cloud-init.conf
```

Применение (не закрывая текущую сессию!):

```bash
sudo sshd -t && echo "Конфигурация корректна"
sudo systemctl disable --now ssh.socket       # иначе порт задаёт ssh.socket (22)
sudo systemctl enable --now ssh.service
sudo systemctl restart ssh
sudo ss -tlnp | grep sshd                     # 0.0.0.0:2222
```

Затем на хосте изменить порт гостя в правиле проброса на 2222 (раздел 3) и проверить `ssh devops` в новом терминале.

## 6. Правила межсетевого экрана

Политики: `deny (incoming)`, `allow (outgoing)`, `disabled (routed)`. Журналирование: `medium`.

| Порт | Действие | Комментарий |
|---|---|---|
| 80/tcp | ALLOW IN | HTTP |
| 443/tcp | ALLOW IN | HTTPS |
| 2222/tcp | LIMIT IN | SSH rate-limited (блокировка источника при ≥ 6 соединениях за 30 с) |

(те же правила для IPv6)

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit 2222/tcp comment 'SSH rate-limited'   # правило для SSH — ДО включения
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'
sudo ufw enable
sudo ufw logging medium
```

Не использовать `ufw allow ssh` — по `/etc/services` это порт 22.

## 7. Снимки состояния

| Снимок | Момент создания | Состояние |
|---|---|---|
| `01-clean-install` | 23.10.2026 06:38 | ОС установлена и обновлена, пользователь `student`, SSH на порту 22 |
| `02-keys-configured` | 23.10.2026 06:39 | пользователь `devops`, вход по ключу, `~/.ssh/config` на хосте |
| `03-ssh-hardened` | 23.10.2026 06:41 | `99-hardening.conf`, порт 2222, проброс 2222→2222 |
| `04-nginx-https` | 23.10.2026 07:02 | Nginx, ресурс `devops.local`, самоподписанный сертификат, HTTP→HTTPS |
| `05-docker-compose` | 23.10.2026 07:10 | Docker Engine, проект `~/app` (приложение + PostgreSQL) запущен |

## 8. Веб-сервер

**Пакет:** `nginx` (1.24.0, репозиторий Ubuntu): `sudo apt install -y nginx`. Профили UFW `Nginx *` не используются —
порты 80/443 уже открыты правилами из раздела 6.

**Конфигурация ресурса:** `/etc/nginx/sites-available/devops-site` (владелец root, 644), включена символической ссылкой
`/etc/nginx/sites-enabled/devops-site`; стандартный ресурс отключён удалением ссылки `/etc/nginx/sites-enabled/default`
(файл в `sites-available` сохранён).

```nginx
# Блок 1: перенаправление HTTP -> HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name devops.local;

    return 301 https://$host$request_uri;
}

# Блок 2: ресурс по HTTPS
server {
    listen 443 ssl;
    listen [::]:443 ssl;

    server_name devops.local;

    ssl_certificate     /etc/ssl/certs/devops.crt;
    ssl_certificate_key /etc/ssl/private/devops.key;
    ssl_protocols       TLSv1.2 TLSv1.3;

    root /var/www/devops-site;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    error_page 404 /404.html;

    access_log /var/log/nginx/devops-site.access.log;
    error_log  /var/log/nginx/devops-site.error.log;
}
```

Применение только так: `sudo nginx -t && sudo systemctl reload nginx` (не `restart`). HSTS не включать.

**Каталог ресурса:** `/var/www/devops-site`, владелец `devops:devops`, каталог `755` (`drwxr-xr-x`), файлы `644`.
`www-data` только читает. Создание:

```bash
sudo mkdir -p /var/www/devops-site
sudo chown -R devops:devops /var/www/devops-site
```

Содержимое доставляется из каталога `site/` репозитория сценарием `scripts/deploy.sh`
(`rsync -avz --delete --chmod=D755,F644`, одно SSH-соединение, проверка `curl --cacert`).

**Сертификат и ключ:**

| Файл | Владелец | Права |
|---|---|---|
| `/etc/ssl/certs/devops.crt` | root:root | 644 |
| `/etc/ssl/private/devops.key` | root:root | 600 (читает только главный процесс nginx) |

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/devops.key \
  -out /etc/ssl/certs/devops.crt \
  -subj "/CN=devops.local" \
  -addext "subjectAltName=DNS:devops.local"
```

Срок действия: 365 дней (с 23.10.2026 по 23.10.2027). На хосте копия сертификата — `~/devops.crt`
(`scp devops:/etc/ssl/certs/devops.crt ~/devops.crt`), используется как доверенный CA: `curl --cacert ~/devops.crt`.

**Хост (Windows):** rsync отсутствует в Git Bash — установлен из MSYS2 (`pacman -S rsync openssh`), вызывается обёрткой
`~/bin/rsync`; в `C:\msys64\etc\nsswitch.conf` задано `db_home: windows`, чтобы ssh из MSYS2 читал тот же `~/.ssh/config`.

## 9. Контейнеризация

**Docker Engine:** установлен из официального репозитория Docker (не пакет `docker.io` из Ubuntu), версия 29.9.2,
Compose-плагин v5.6.1.

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**Группа docker:** только `devops` (у него есть sudo; участник группы docker фактически равен root):
`sudo usermod -aG docker devops`, затем новая SSH-сессия.

**Проект:** `/home/devops/app` (`~/app`) — копия каталога `app/` репозитория. Доставка с хоста:

```bash
rsync -avz --delete --exclude=.env app/ devops:app/
```

Состав: `Dockerfile` (python:3.12-slim, пользователь `app`, gunicorn на 5000), `requirements.txt`, `app.py`,
`.dockerignore` (`.env`, `__pycache__/`, `*.pyc`), `.env.example`, `docker-compose.yml`.

**Файл .env:** `/home/devops/app/.env`, владелец devops, права **600**, в репозиторий не попадает (`.gitignore`).
Создание на сервере:

```bash
cd ~/app && cp .env.example .env && chmod 600 .env
sed -i "s/^POSTGRES_PASSWORD=.*/POSTGRES_PASSWORD=$(openssl rand -hex 16)/" .env
```

Переменные: `POSTGRES_DB=app`, `POSTGRES_USER=app`, `POSTGRES_PASSWORD=<случайный>`, `DB_HOST=db`.

**Запуск:** `cd ~/app && docker compose up -d --build`. Контейнеры `app-app-1` (образ `devops-app:1.0`) и
`app-db-1` (`postgres:16-alpine`, healthcheck `pg_isready`), политика `restart: unless-stopped`.

**Публикуемые порты и адреса:**

| Сервис | Порт в контейнере | Публикация | Доступ |
|---|---|---|---|
| app | 5000 | `127.0.0.1:5000:5000` | только с самого сервера (Nginx) |
| db | 5432 | не публикуется | только из сети `app_backend` по имени `db` |

Публиковать порт на `0.0.0.0` нельзя: правила Docker в iptables обходят UFW.

**Сеть и тома:** сеть `app_backend` (bridge), именованный том `app_db_data` → `/var/lib/postgresql/data`.
`docker compose down` том сохраняет, `docker compose down -v` — удаляет (данные БД теряются).

**Обратный прокси:** в HTTPS-блок `/etc/nginx/sites-available/devops-site` добавлено:

```nginx
    location /app/ {
        proxy_pass http://127.0.0.1:5000/;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
```

`sudo nginx -t && sudo systemctl reload nginx`. Статический ресурс `/` сохранён, приложение — `https://devops.local/app/`.

## 10. Ansible

**Расположение проекта:** каталог `ansible/` этого репозитория. Управляющий узел — хост (WSL,
`~/devops-course-2026`, вне `/mnt/c`: на Windows-диске `ansible.cfg` игнорируется из-за world-writable
прав). Управляемый узел — `devops-vm` (`192.168.56.101`, Host-only, SSH на порту 22). Коллекции:
`ansible-galaxy collection install -r ansible/requirements.yml` (ansible.posix 1.6.2,
community.docker 4.5.0, community.general 9.5.0).

**Inventory и учётные записи:**

| Файл | Пользователь | Аутентификация | Назначение |
|---|---|---|---|
| `inventory/bootstrap.ini` | `student` | SSH по паролю, sudo по паролю (`--ask-pass --ask-become-pass`, нужен sshpass) | первичный запуск на чистой VM |
| `inventory/prod.ini` | `devops` | ключ `~/.ssh/devops_vm`, sudo NOPASSWD | все повторные запуски; `ansible.cfg` указывает на него |

Переменные в `group_vars/all.yml`: `app_image=ghcr.io/nekithogogo/devops-ci-app`,
`app_tag=f4f0db109dfaf4682c9e08367d945336febe2f2e` (полный SHA зелёного коммита из ПР № 10),
`app_container_name=devops-ci-app`, порты `127.0.0.1:5000 -> 5000`. Образ опубликован в GHCR
(пакет привязан к репозиторию devops-ci-app) и доступен на чтение публично.

**Роли** (`site.yml`, hosts `vm`, `become: true`):

| Роль | Ответственность |
|---|---|
| `base` | проверка платформы (Ubuntu 24.04/26.04 amd64), базовые пакеты, официальный репозиторий Docker (deb822), Docker Engine, служба docker |
| `ssh` | пользователь `devops`, его ключ и NOPASSWD-sudoers, hardening sshd (`00-ansible-hardening.conf`: no root/password), UFW: allow 22, 80 |
| `nginx` | пакет nginx, vhost reverse proxy `devops-ci-app.conf.j2` на `127.0.0.1:5000`, отключение default-сайта, reload через handler с `nginx -t` |
| `app` | `docker pull` образа по SHA, контейнер `devops-ci-app` (`restart: unless-stopped`), ожидание `/health` |

**Порядок запуска:**

```bash
cd ~/devops-course-2026/ansible
# первичный запуск на чистой VM (интерактивно: пароль SSH и sudo student)
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass
# повторные запуски (неинтерактивно, по ключу devops)
ansible all -m ping
ansible-playbook site.yml
# read-only аудит результата: дважды, ожидается changed=0
ansible-playbook verify.yml
```

`verify.yml` ничего не меняет: assert по `sshd -T` (`passwordauthentication no`,
`permitrootlogin no`), `State.Running` контейнера `devops-ci-app` и ответу
`{"status":"ok"}` на `http://127.0.0.1:5000/health`. Доступ снаружи — через Nginx:
`curl http://192.168.56.101/`.
