# ansible-m7t — Minecraft Fabric сервер «Backrooms»

Ansible-плейбук для автоматической раскатки **Minecraft-сервера на Fabric 1.20.1**
со сборкой модов вокруг **backrooms**-мода [Dreamshift](https://modrinth.com/mod/dreamshift).
Один прогон `ansible-playbook` разворачивает чистый сервер «под ключ»: Java, Fabric,
моды (тянутся напрямую из Modrinth API), автозапуск через systemd и правило в firewall.

## Что делает плейбук

| Шаг | Роль | Описание |
|-----|------|----------|
| Установка Java 17 (JRE headless) | `java` | `openjdk-17-jre-headless` через apt |
| Системный пользователь `minecraft` | `minecraft` | без home и без shell (`/usr/sbin/nologin`) |
| Рабочая директория `/opt/minecraft` + `mods/` | `minecraft` | владелец — сервисный пользователь |
| Установка Fabric server | `minecraft` | скачивает fabric-installer и создаёт `fabric-server-launch.jar` |
| Загрузка модов | `minecraft` | запрашивает Modrinth API и качает последнюю версию каждого мода под `fabric/1.20.1` |
| Принятие EULA | `minecraft` | пишет `eula=true` в `eula.txt` |
| `server.properties` | `minecraft` | задаёт `server-port` и `online-mode=false` |
| systemd unit `minecraft.service` | `minecraft` | автозапуск + рестарт при падении |
| Правило firewall | `minecraft` | ставит UFW и открывает игровой порт |

## Состав сборки (моды)

Моды скачиваются автоматически из Modrinth по слагам из [`group_vars/all.yml`](group_vars/all.yml):

| Мод | Роль в сборке |
|-----|---------------|
| **dreamshift** | основной backrooms-мод (измерение «Закулисье») |
| **immersiveportals** | бесшовные порталы / переходы между измерениями |
| **fabric-api** | базовый API Fabric (зависимость) |
| **architectury-api** | кросс-лоадер API (зависимость) |
| **cloth-config** | библиотека конфигов (зависимость) |

## Требования

**Управляющая машина (control node):**

- Ansible (core 2.15+)
- Коллекция `community.general` — используется модуль `ufw`:
  ```bash
  ansible-galaxy collection install community.general
  ```
- SSH-доступ к целевому серверу (по ключу)

**Целевой сервер (managed node):**

- Debian/Ubuntu (используется модуль `apt`)
- Доступ `root` / `sudo` (плейбук работает с `become: true`)
- Выход в интернет (загрузка Fabric, Minecraft и модов)

## Структура проекта

```
ansible-m7t/
├── ansible.cfg                 # host_key_checking = False
├── site.yml                    # точка входа: роли java + minecraft
├── inventory/
│   └── hosts.yml               # целевой хост (укажи IP и имя)
├── group_vars/
│   └── all.yml                 # версии, порт, память, список модов
└── roles/
    ├── java/
    │   └── tasks/main.yml      # установка OpenJDK 17
    └── minecraft/
        ├── tasks/main.yml      # основная логика раскатки
        ├── handlers/main.yml   # рестарт сервиса
        └── templates/
            └── minecraft.service.j2   # systemd unit
```

## Настройка

### 1. Инвентарь — [`inventory/hosts.yml`](inventory/hosts.yml)

Укажи реальный IP и убедись, что имя хоста/группы совпадает с `hosts:` в [`site.yml`](site.yml):

```yaml
all:
  hosts:
    mc-host:                    # это имя должно совпадать с hosts: в site.yml
      ansible_host: 203.0.113.10
      ansible_user: root
```


### 2. Переменные — [`group_vars/all.yml`](group_vars/all.yml)

```yaml
mc_user: minecraft            # системный пользователь сервера
mc_home: /opt/minecraft       # рабочая директория
mc_memory_max: "6G"           # -Xmx
mc_memory_min: "2G"           # -Xms
mc_port: 25565                # игровой порт (server-port + правило UFW)

fabric_installer_version: "1.0.1"
mc_version: "1.20.1"          # версия Minecraft
mc_game_version: "1.20.1"     # версия для фильтра модов в Modrinth
mc_loader: "fabric"

mod_slugs:                    # слаги модов на Modrinth
  - dreamshift
  - fabric-api
  - architectury-api
  - cloth-config
  - immersiveportals
```

## Запуск

```bash
# при необходимости — установить коллекцию
ansible-galaxy collection install community.general

# проверить связь
ansible -i inventory/hosts.yml all -m ping

# раскатать сервер
ansible-playbook -i inventory/hosts.yml site.yml
```

## После установки

```bash
# статус
systemctl status minecraft

# логи
journalctl -u minecraft -f

# управление
systemctl restart minecraft
systemctl stop minecraft
```

Сервер слушает порт `{{ mc_port }}` (по умолчанию `25565`). Учти, что
`online-mode=false` — проверка лицензии Mojang отключена (offline-режим).

## Заметки по эксплуатации

- **Идемпотентность.** Fabric-server ставится один раз (`creates: fabric-server-launch.jar`),
  повторный прогон его не переустанавливает. Моды же перекачиваются каждый раз — качается
  последняя подходящая версия с Modrinth, так что список может «поехать» между запусками.
- **UFW.** Модулю `community.general.ufw` нужен установленный бинарник `ufw` — плейбук ставит
  его перед настройкой firewall. Текущая политика — `allow` (firewall фактически открыт);
  для белого списка смени на `policy: deny` и добавь явные правила для SSH и игрового порта.
- **Память.** `-Xmx6G` — убедись, что на сервере достаточно RAM, иначе JVM не стартует.
