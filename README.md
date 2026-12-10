# Ansible: установка и разбор работы плейбука

## 1. Что такое Ansible и зачем он нужен

Ansible — это **агентless**-система управления конфигурациями. Ей не нужен агент на целевых серверах: она подключается по **SSH** (или локально) и выполняет задачи через модули Python. Ключевые понятия:

| Термин | Что это |
|---|---|
| **Inventory** | Файл со списком хостов, сгруппированных по ролям (app, db и т.д.) |
| **Playbook** | YAML-файл со сценарием: какие хосты, какие задачи, какие переменные |
| **Role** | Переиспользуемый набор задач/шаблонов/переменных с чёткой структурой |
| **Task** | Одна атомарная операция (установить пакет, скопировать файл) |
| **Handler** | Задача, которая запускается только по сигналу `notify` (например, рестарт службы) |
| **Facts** | Системные переменные, которые Ansible собирает автоматически (`ansible_facts['os_family']` и т.д.) |
| **Идемпотентность** | Повторный прогон не меняет систему, если она уже в целевом состоянии |

**Целевое состояние (Target State)** — точное описание конфигурации, служб, пользователей и пакетов, в котором должна находиться система после успешного выполнения автоматизации. Именно это мы фиксируем в роли.

**Почему роль, а не однофайловый плейбук?** Плейбук из десятков разнородных задач быстро становится нечитаемым. Роль структурирует код, изолирует переменные и позволяет переиспользовать логику в Dev/Stage/Prod.

---

## 2. Установка инструментов с нуля

### 2.1. Зачем pyenv + pipx

- **pyenv** — позволяет держать несколько версий Python и не ломать системный Python.
- **pipx** — устанавливает Python-приложения (включая Ansible) в изолированные окружения, чтобы их зависимости не конфликтовали.

### 2.2. Установка pyenv

```bash
# Зависимости для сборки Python
sudo apt update
sudo apt install -y make build-essential libssl-dev zlib1g-dev \
  libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm \
  libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev \
  libffi-dev liblzma-dev git

# Установка pyenv
curl https://pyenv.run | bash
```

Добавьте в `~/.bashrc` (или `~/.zshrc`):

```bash
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
```

Перезагрузите shell: `exec "$SHELL"`.

### 2.3. Установка Python и pipx

```bash
pyenv install 3.12.4
pyenv global 3.12.4

python -m pip install --user pipx
python -m pipx ensurepath
```

Перезапустите shell, чтобы `pipx` попал в `PATH`.

### 2.4. Установка Ansible

```bash
pipx install ansible
# или только ядро + коллекции по необходимости:
# pipx install ansible-core
```

Проверка:

```bash
ansible --version
ansible-galaxy --version
```

> **Факт:** `ansible` (community-пакет) включает `ansible-core` + набор коллекций (`ansible.builtin`, `community.general` и др.). Для нашего урока достаточно `ansible`, но в продакшене часто ставят `ansible-core` и подтягивают только нужные коллекции через `requirements.yml`.

### 2.5. Проверка SSH-доступа

Ansible работает по SSH. Убедитесь, что с рабочей машины можно зайти на целевой сервер **без пароля** (по ключу):

```bash
ssh -i ~/.ssh/id_rsa ubuntu@192.168.1.10 'echo OK'
```

Если не работает — настройте ключи (`ssh-copy-id`) и `sudo` без пароля для пользователя (или используйте `become` с паролем через `--ask-become-pass`).

---

## 3. Структура проекта и первые файлы

Создайте рабочий каталог:

```bash
mkdir -p ~/ansible-lab && cd ~/ansible-lab
```

Итоговая структура:

```
ansible-lab/
├── ansible.cfg       # главный конфиг
├── inventory.ini     # хосты и группы
├── site.yml          # главная точка входа (playbook)
└── roles/
    └── docker_setup/ # наша роль
```

### 3.1. `ansible.cfg` — минимум для старта

```ini
[defaults]
inventory = ./inventory.ini
roles_path = ./roles
host_key_checking = False
retry_files_enabled = False
stdout_callback = yaml
interpreter_python = auto_silent
```

> **Факт:** `host_key_checking = False` удобно в лаборатории, но **в продакшене** лучше оставить `True` и управлять `known_hosts` явно. `interpreter_python = auto_silent` убирает предупреждения о версии Python на целевых хостах.

### 3.2. `inventory.ini` — пример

```ini
[app_servers]
app-node-01 ansible_host=192.168.1.10 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa
app-node-02 ansible_host=192.168.1.11 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa

[db_servers]
db-node-01  ansible_host=192.168.1.20 ansible_user=ubuntu

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

> **Факт:** Группа `[all:vars]` задаёт переменные для **всех** хостов. Если на целевых машинах нет `/usr/bin/python3`, Ansible не сможет выполнить модули — это первая причина ошибок «ModuleNotFoundError» на свежих серверах.

### 3.3. `site.yml` — каркас

```yaml
---
- name: Подготовка инфраструктурных серверов под запуск Docker
  hosts: app_servers
  become: yes
  vars:
    docker_users:
      - deploy
      - alex
    docker_log_max_size: "50m"
    docker_log_max_file: "5"
  roles:
    - role: docker_setup
```

---

## 4. Генерация первой роли

```bash
cd ~/ansible-lab
ansible-galaxy role init docker_setup
```

Будет создано дерево:

```
docker_setup/
├── defaults/main.yml        # переменные с наименьшим приоритетом
├── files/                   # статические файлы для copy
├── handlers/main.yml        # обработчики (notify)
├── meta/main.yml            # метаданные (автор, поддерживаемые ОС)
├── README.md
├── tasks/main.yml           # точка входа задач
├── templates/               # Jinja2-шаблоны (.j2)
├── tests/                   # тестовые плейбуки
└── vars/main.yml            # внутренние переменные с высоким приоритетом
```

> **Факт:** `ansible-galaxy role init` создаёт скелет с примерами в `meta/main.yml` и `tests/test.yml`. Их можно смело править. Если роль лежит не в `roles/`, укажите путь через `--role-skeleton` или переместите каталог.

**Зачем такая структура:** конфиги — только в `templates/`, параметры — в `defaults/`, логика — в `tasks/`. Меняя лимит логов, вы не трогаете код установки пакетов.

---

## 5. Наполнение роли docker_setup

### 5.1. `defaults/main.yml`

```yaml
---
docker_users: []
docker_log_driver: "json-file"
docker_log_max_size: "10m"
docker_log_max_file: "3"
docker_service_state: started
docker_service_enabled: yes
docker_cgroup_driver: "systemd"
```

> **Факт:** Переменные из `defaults/` имеют **наименьший приоритет** — их легко переопределить из `site.yml`, inventory или `--extra-vars`. Это делает роль универсальной.

### 5.2. `tasks/main.yml` — модульное разделение

```yaml
---
- name: Проверка совместимости операционной системы
  ansible.builtin.include_tasks: precheck.yml
- name: Удаление устаревших версий Docker
  ansible.builtin.include_tasks: remove_old.yml
- name: Установка системных зависимостей
  ansible.builtin.include_tasks: prerequisites.yml
- name: Настройка GPG-ключа и репозитория Docker
  ansible.builtin.include_tasks: repository.yml
- name: Установка пакетов Docker Engine
  ansible.builtin.include_tasks: install.yml
- name: Настройка файла конфигурации daemon.json
  ansible.builtin.include_tasks: configure.yml
- name: Настройка службы и прав доступа пользователей
  ansible.builtin.include_tasks: service.yml
```

> **Факт:** `include_tasks` подключает файлы **динамически** во время выполнения (можно использовать переменные в имени файла). `import_tasks` — статически на этапе парсинга. Для простых ролей разница не критична, но `include_tasks` гибче.

### 5.3. `tasks/precheck.yml`

```yaml
---
- name: Проверить, что ОС принадлежит семейству Debian
  ansible.builtin.assert:
    that:
      - ansible_facts['os_family'] == 'Debian'
    fail_msg: "Эта роль поддерживается только на Debian/Ubuntu систем!"
    success_msg: "Операционная система валидна."
```

> **Факт:** `assert` прерывает плейбук **немедленно** при невыполнении условия. Это лучше, чем упасть на середине установки пакетов и оставить систему в непредсказуемом состоянии.

### 5.4. `tasks/remove_old.yml`

```yaml
---
- name: Удалить старые варианты Docker-пакетов
  ansible.builtin.apt:
    name:
      - docker
      - docker-engine
      - docker.io
      - containerd
      - runc
    state: absent
```

> **Факт:** В Ubuntu `docker.io` — это **другой** пакет (из репозиториев Canonical), конфликтующий с `docker-ce`. Удаление старых версий предотвращает конфликты имён файлов и systemd-юнитов.

### 5.5. `tasks/prerequisites.yml`

```yaml
---
- name: Установить базовые пакеты для работы с HTTPS-репозиториями
  ansible.builtin.apt:
    name:
      - ca-certificates
      - curl
      - gnupg
      - apt-transport-https
    state: present
    update_cache: yes
```

> **Факт:** `update_cache: yes` — аналог `apt-get update`. Без него apt может не найти новые пакеты. `apt-transport-https` в новых Ubuntu уже не нужен (apt умеет HTTPS нативно), но оставлен для совместимости со старыми версиями.

### 5.6. `tasks/repository.yml`

```yaml
---
- name: Создать каталог для хранения ключей репозиториев
  ansible.builtin.file:
    path: /etc/apt/keyrings
    state: directory
    mode: '0755'

- name: Скачать и добавить официальный GPG-ключ Docker
  ansible.builtin.get_url:
    url: https://download.docker.com/linux/ubuntu/gpg
    dest: /etc/apt/keyrings/docker.asc
    mode: '0644'
    force: no

- name: Добавить официальный APT-репозиторий Docker
  ansible.builtin.apt_repository:
    repo: "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu {{ ansible_facts['distribution_release'] }} stable"
    state: present
    filename: docker
```

> **Факт:** `force: no` у `get_url` означает «не перекачивать, если файл уже есть» — идемпотентность. `signed-by=` в строке репозитория — современный (начиная с Ubuntu 22.04 / Debian 12) способ привязки ключа к конкретному репозиторию вместо глобального `apt-key`.

### 5.7. `tasks/install.yml`

```yaml
---
- name: Установить Docker Engine, CLI и плагин Compose
  ansible.builtin.apt:
    name:
      - docker-ce
      - docker-ce-cli
      - containerd.io
      - docker-buildx-plugin
      - docker-compose-plugin
    state: present
    update_cache: yes
```

> **Факт:** `docker-compose-plugin` — это **Compose V2** (команда `docker compose`), а не устаревший `docker-compose` (V1). V1 официально не поддерживается с июля 2023 года.

### 5.8. `templates/daemon.json.j2`

```json
{
  "log-driver": "{{ docker_log_driver }}",
  "log-opts": {
    "max-size": "{{ docker_log_max_size }}",
    "max-file": "{{ docker_log_max_file }}"
  },
  "exec-opts": ["native.cgroupdriver={{ docker_cgroup_driver }}"]
}
```

> **Факт:** `native.cgroupdriver=systemd` — рекомендованный драйвер cgroups для systemd-систем (Ubuntu/Debian). Без него возможны конфликты с kubelet и нестабильность при высокой нагрузке.

### 5.9. `tasks/configure.yml`

```yaml
---
- name: Создать каталог конфигурации Docker
  ansible.builtin.file:
    path: /etc/docker
    state: directory
    mode: '0755'

- name: Применить конфигурационный файл daemon.json из шаблона
  ansible.builtin.template:
    src: daemon.json.j2
    dest: /etc/docker/daemon.json
    owner: root
    group: root
    mode: '0644'
  notify: Перезапустить службу Docker
```

> **Факт:** `template` сравнивает **отрендеренный** результат с файлом на сервере. Если совпадает — статус `ok`, `notify` не срабатывает. Это ключ к тому, что хэндлер не перезапускает Docker зря.

### 5.10. `tasks/service.yml`

```yaml
---
- name: Убедиться, что системная группа docker существует
  ansible.builtin.group:
    name: docker
    state: present

- name: Добавить пользователей в группу docker
  ansible.builtin.user:
    name: "{{ item }}"
    groups: docker
    append: yes
  loop: "{{ docker_users }}"
  when: docker_users | length > 0

- name: Обеспечить запуск и автозагрузку службы Docker
  ansible.builtin.service:
    name: docker
    state: "{{ docker_service_state }}"
    enabled: "{{ docker_service_enabled }}"
```

> **Факт:** `append: yes` критичен — без него `user` **перезапишет** список групп пользователя, оставив только `docker`. Это частая и опасная ошибка. `when: docker_users | length > 0` защищает от пустого `loop`.

### 5.11. `handlers/main.yml`

```yaml
---
- name: Перезапустить службу Docker
  ansible.builtin.service:
    name: docker
    state: restarted
```

> **Факт:** Хэндлеры выполняются **в конце** плейбука (после всех задач), даже если `notify` был вызван в середине. Если несколько задач дергают один хэндлер — он выполнится **один раз**.

---

## 6. Инвентарь и главный плейбук

### 6.1. `inventory.ini`

```ini
[app_servers]
app-node-01 ansible_host=192.168.1.10 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa
app-node-02 ansible_host=192.168.1.11 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa

[db_servers]
db-node-01  ansible_host=192.168.1.20 ansible_user=ubuntu

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

### 6.2. `site.yml`

```yaml
---
- name: Подготовка инфраструктурных серверов под запуск Docker
  hosts: app_servers
  become: yes
  vars:
    docker_users:
      - deploy
      - alex
    docker_log_max_size: "50m"
    docker_log_max_file: "5"
  roles:
    - role: docker_setup
```

### 6.3. Проверка перед запуском

```bash
# 1. Синтаксис
ansible-playbook -i inventory.ini site.yml --syntax-check

# 2. Ping всех хостов
ansible -i inventory.ini app_servers -m ping

# 3. Dry-run (что изменится, без реальных изменений)
ansible-playbook -i inventory.ini site.yml --check --diff
```

> **Факт:** `--check` + `--diff` — лучший способ увидеть, что именно изменится (какие файлы, какие строки), **не трогая** серверы. Но не все модули поддерживают check mode (например, `command`/`shell` — только с `check_mode: false`).

### 6.4. Запуск

```bash
ansible-playbook -i inventory.ini site.yml
```

Если `become` требует пароль:

```bash
ansible-playbook -i inventory.ini site.yml --ask-become-pass
```

---

## 7. Запуск и пошаговый разбор выполнения

### 7.1. Хронология

```
[Команда CLI] -> [Сбор фактов] -> [Проверка ОС] -> [Удаление старых пакетов]
  -> [Зависимости и GPG] -> [Установка Docker] -> [Конфигурация daemon.json]
  -> [Служба и Права] -> [Хэндлеры] -> [Отчет]
```

### 7.2. Этап 1: Чтение конфигурации и соединение

Ansible читает `inventory.ini`, находит хосты `[app_servers]` (192.168.1.10, 192.168.1.11). Читает `site.yml`, видит `become: yes` и устанавливает SSH-соединение от имени `ubuntu`.

### 7.3. Этап 2: Сбор фактов (Gathering Facts)

Запускается модуль `setup`. Собираются:
- `ansible_facts['os_family']` — семейство ОС (Debian)
- `ansible_facts['distribution_release']` — кодовое имя (jammy, bookworm)
- архитектура, сетевые интерфейсы

> **Факт:** Сбор фактов можно отключить (`gather_facts: no`) для ускорения, если роль не использует facts. Но наша роль использует `os_family` и `distribution_release` — оставляем включённым.

### 7.4. Этап 3: Последовательное выполнение задач

| Файл | Что делает | Возможный статус |
|---|---|---|
| `precheck.yml` | `assert os_family == Debian` | `ok` / `failed` (прерывание) |
| `remove_old.yml` | `apt: state=absent` старых пакетов | `ok` (если не было) / `changed` |
| `prerequisites.yml` | Установка curl, gnupg, ca-certificates | `ok` / `changed` |
| `repository.yml` | keyrings, ключ `docker.asc`, репозиторий | `changed` при первом прогоне |
| `install.yml` | `apt update` + `docker-ce`, `containerd.io` и др. | `changed` при установке |
| `configure.yml` | Рендер `daemon.json.j2` → `/etc/docker/daemon.json` | `changed` если файл изменился |
| `service.yml` | Группа `docker`, `append: yes`, служба `started/enabled` | `ok` / `changed` |

**Логика `configure.yml`:**
1. Подставляет `50m`, `5`, `json-file` в Jinja2.
2. Сравнивает с существующим `/etc/docker/daemon.json`.
3. Если изменился — пишет файл + `notify` хэндлера, статус `changed`.
4. Если не менялся — `ok`, хэндлер не дергается.

### 7.5. Этап 4: Хэндлеры

Если `configure.yml` вернул `changed`, в конце плейбука выполняется `systemctl restart docker`. Если конфигурация не менялась — этап пропускается полностью.

### 7.6. Этап 5: PLAY RECAP

```
PLAY RECAP *****************************************************************
app-node-01  : ok=8  changed=3  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
app-node-02  : ok=8  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```

| Поле | Значение |
|---|---|
| `ok` | Задач, где система уже была или приведена в целевое состояние |
| `changed` | Задач, где внесены реальные изменения |
| `unreachable` | Хосты, до которых не достучались (SSH) |
| `failed` | Ошибки выполнения |
| `skipped` | Задачи, пропущенные по `when` |

> **Факт:** Второй прогон **должен** дать `changed=0` на всех хостах — это признак идемпотентности. Если `changed` не ноль, значит, какая-то задача не идемпотентна (например, `command`/`shell` без `creates`/`changed_when`).

### 7.7. Проверка результата на сервере

```bash
ssh ubuntu@192.168.1.10 'docker --version'
ssh ubuntu@192.168.1.10 'docker compose version'
ssh ubuntu@192.168.1.10 'sudo systemctl status docker --no-pager'
ssh ubuntu@192.168.1.10 'cat /etc/docker/daemon.json'
ssh ubuntu@192.168.1.10 'id deploy'   # должен быть в группе docker
```

> **Факт:** После добавления в группу `docker` пользователю нужно **перелогиниться** (или выполнить `newgrp docker`), иначе `docker ps` без `sudo` не заработает — группы применяются при входе в сессию.

---

## 8. Универсальный модуль package: плюсы и минусы

Ansible имеет `ansible.builtin.package`, который сам определяет пакетный менеджер (`apt`, `dnf`, `yum`, `zypper`). Почему же для Docker выбран `apt`?

### 8.1. Когда используется `package`

Для базовых кроссплатформенных утилит с одинаковыми именами пакетов:

```yaml
- name: Установка базовых утилит (кроссплатформенно)
  ansible.builtin.package:
    name:
      - curl
      - git
      - htop
    state: present
```

### 8.2. Почему для Docker — `apt`

**1. Разная логика репозиториев.** Debian/Ubuntu: GPG-ключ `.asc` + строка в `sources.list.d/`. RHEL/CentOS: `.repo`-файл в `yum.repos.d/`. Универсального модуля для этого нет.

**2. Специфичные параметры.** У `apt` есть `update_cache`, `force_apt_get`, `autoremove` — у `package` их нет или они работают иначе.

**3. Явная привязка к ОС.** В `precheck.yml` стоит `assert os_family == 'Debian'` — использование `apt` делает код явным и предсказуемым.

### 8.3. Итоговая рекомендация

| Сценарий | Модуль | Причина |
|---|---|---|
| Стандартные утилиты (git, htop, nginx) | `ansible.builtin.package` | Кроссплатформенность |
| Сложные сторонние репозитории (Docker, PostgreSQL, K8s) | `apt` / `yum` / `dnf` | Разная логика ключей |
| Роль под конкретную ОС | Специфичный модуль | Доступ к узким опциям |

> **Факт:** Даже в «универсальных» ролях часто делают `when: ansible_os_family == 'Debian'` → `include_tasks: debian.yml`, `when: ansible_os_family == 'RedHat'` → `include_tasks: redhat.yml`. Это гибридный подход: структура одна, а пакетные менеджеры — разные.

## Дополнительные материалы

- Установка Docker Engine на Ubuntu: <https://docs.docker.com/engine/install/ubuntu/>
- Структура ролей Ansible: <https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html>
- Настройка `daemon.json`: <https://docs.docker.com/engine/reference/commandline/dockerd/#daemon-configuration-file>
- Ansible Best Practices: <https://docs.ansible.com/ansible/latest/tips_tricks/ansible_tips_tricks.html>
- `ansible-lint` для проверки качества ролей: <https://ansible.readthedocs.io/projects/lint/>

> **Финальный факт:** Перед продакшеном прогоняйте роль через `ansible-lint` и `--check --diff` на staging-окружении. Это ловит 90% ошибок до того, как они попадут на боевые серверы.