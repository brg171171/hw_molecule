# Ansible-роль Vector

Роль устанавливает Vector на Debian 12 (amd64), настраивает чтение строк из учебного файла и отправляет их по HTTP в таблицу `logs.events` в ClickHouse. В конце обычного запуска роль выполняет SQL-запрос и проверяет, что в таблице есть контрольное сообщение `ansible-lab-ready`. Документация описывает [реализацию роли версии 1.0.2](https://github.com/brg171171/vector-role/blob/1.0.2/tasks/main.yml).

## Требования

- **Узел Vector:** Debian 12, архитектура amd64, systemd и права `sudo` для установки DEB-пакета, записи конфигурации и управления службой.
- **Пакет Vector:** ВМ должна иметь доступ к источнику DEB либо уже иметь в `/var/cache/` пакет нужной версии с ожидаемой контрольной суммой.
- **ClickHouse:** до запуска роли должны существовать база `logs` и таблица `logs.events` со столбцом `message String`. В [playbook стенда](https://github.com/brg171171/ansible-role-playbook) их подготавливает play для ClickHouse; эта роль их не создаёт.
- **Сеть и доступ:** с ВМ Vector должен быть доступен HTTP-порт ClickHouse (по умолчанию TCP/8123). Учебная конфигурация не передаёт логин или пароль: ClickHouse должен разрешать вставку в таблицу и проверочный запрос с этой ВМ. Порт не требуется открывать в интернет. См. [шаблон конфигурации](https://github.com/brg171171/vector-role/blob/1.0.2/templates/vector.yaml.j2).

## Параметры роли

Пользовательские настройки находятся в [defaults/main.yml](https://github.com/brg171171/vector-role/blob/1.0.2/defaults/main.yml). Переопределяйте их через inventory, `group_vars` или `vars` вызывающего playbook.

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `vector_clickhouse_host` | `""` | **Обязательная.** IP или DNS-имя ClickHouse без `http://` и номера порта. Используйте адрес, доступный именно с ВМ Vector. |
| `vector_clickhouse_port` | `8123` | HTTP-порт ClickHouse, не порт нативного протокола. |
| `vector_input_file` | `/var/log/vector-lab.log` | Путь к учебному файлу. Роль управляет его содержимым; родительский каталог должен существовать. |
| `vector_version` | `0.50.0-1` | Версия DEB-пакета Vector, не версия Ansible-роли. |
| `vector_sha256` | `5adf6b72d37e081db50efc21228ddde17f566badacddbed162768fa66ee39eac` | SHA-256 DEB-пакета. При смене версии укажите контрольную сумму нового пакета. |
| `vector_package_base_url` | `https://apt.vector.dev/pool/v/ve` | Базовый URL каталога с пакетом, без имени файла. |

**Не указывайте рабочий журнал приложения в `vector_input_file`.** Роль не просто читает этот путь: задача `Supply example input line` приводит файл к содержимому `ansible-lab-ready` с переводом строки. При повторном запуске дописанные вручную строки будут удалены из файла ([задачи роли](https://github.com/brg171171/vector-role/blob/1.0.2/tasks/main.yml)).

В [vars/main.yml](https://github.com/brg171171/vector-role/blob/1.0.2/vars/main.yml) заданы внутренние параметры реализации: служба `vector`, бинарник `/usr/bin/vector`, конфигурация `/etc/vector/vector.yaml`, каталог данных `/var/lib/vector` и путь к пакету `/var/cache/vector_<версия>_amd64.deb`. Имена базы `logs` и таблицы `events` зафиксированы в [шаблоне](https://github.com/brg171171/vector-role/blob/1.0.2/templates/vector.yaml.j2), а не задаются через defaults.

## Установка и запуск

Добавьте роль в `requirements.yml` проекта под именем `vector`:

```yaml
---
- name: vector
  src: https://github.com/brg171171/vector-role.git
  scm: git
  version: "1.0.2"
```

Установите её рядом с playbook:

```bash
ansible-galaxy role install -r requirements.yml -p ./roles
```

Пример `vector.yml` для inventory `prod.yml` с группой `vector`. Подставьте **внутренний адрес своего ClickHouse**, а не адрес управляющего компьютера:

```yaml
---
- name: Install Vector and send logs to ClickHouse
  hosts: vector
  become: true
  gather_facts: false
  vars:
    vector_clickhouse_host: "10.83.0.28"  # Пример внутреннего адреса ClickHouse
  roles:
    - role: vector
```

```bash
ansible-playbook -i prod.yml vector.yml --diff
```

В [общем playbook стенда](https://github.com/brg171171/ansible-role-playbook) отдельный файл создавать не нужно: после подготовки ClickHouse и экспорта переменных стенда запустите `ansible-playbook -i prod.yml site.yml --limit vec01 --tags vector --diff`.

## Проверка результата

Во время установки конфигурация проверяется командой `vector validate`; при её изменении [обработчик](https://github.com/brg171171/vector-role/blob/1.0.2/handlers/main.yml) перезапускает службу. Чтобы независимо проверить службу на ВМ Vector, выполните с управляющего компьютера:

```bash
ansible -i prod.yml vector -b -m ansible.builtin.command -a 'systemctl is-active vector'
```

Ожидаемый ответ: `active`. Чтобы проверить доставку данных, выполните в LightHouse или `clickhouse-client`:

```sql
SELECT count() AS received
FROM logs.events
WHERE message = 'ansible-lab-ready';
```

Ожидается `received >= 1`. При повторном прогоне уже существующая строка также удовлетворяет проверке: это не доказательство доставки нового события. В режиме `--check` [роль пропускает SQL-проверку](https://github.com/brg171171/vector-role/blob/1.0.2/tasks/main.yml), поэтому для проверки доставки нужен обычный запуск.
