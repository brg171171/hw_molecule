# Тестирование роли Vector

Сценарий `default` устанавливает Vector на две системы и проверяет доставку новых событий в настоящий ClickHouse. Тесты не используют ВМ в Yandex Cloud, инвентарь `prod.yml`, SSH-ключи или рабочую базу данных.

## Ознакомительный запуск роли ClickHouse

В [роли ClickHouse 1.13](https://github.com/AlexeySetevoi/ansible-clickhouse/tree/1.13/molecule/ubuntu_xenial) выполнен `molecule test -s ubuntu_xenial`. На Molecule 26.12.0 сценарий завершился до создания контейнера: современная схема не принимает его поле `verifier.playbooks`. Чужая роль не изменялась. Это ознакомительный этап, а не результат теста Vector.

![Ошибка проверки старой схемы сценария ClickHouse](docs/testing/clickhouse-xenial.png)

## Полный сценарий: Docker

| Тестовый узел | Что проверяется |
|---|---|
| `ubuntu:latest` | Установка DEB с проверкой SHA-256, YAML-конфигурация, systemd, доставка события |
| `oraclelinux:8` | Установка RPM с проверкой SHA-256, те же проверки |
| `clickhouse/clickhouse-server:24.8-alpine` | Реальная таблица `logs.events` в отдельном контейнере; порт наружу не публикуется |

Требования: отдельный учебный Docker Engine (Linux, x86_64), интернет, Python 3.12 и свободное место под образы. Сценарий использует привилегированные контейнеры с systemd. Имена `vector-hw-ubuntu`, `vector-hw-oracle`, `vector-hw-ch` и сеть `vector-hw-net` зарезервированы для этого теста: стадия destroy удаляет ресурсы с этими именами. Не запускайте на общем production-демоне. Образы `ubuntu:latest` и `oraclelinux:8` взяты по условию ДЗ, поэтому их содержимое может со временем измениться.

Из корня репозитория в Ubuntu/WSL:

```bash
python3.12 -m venv ~/.venvs/vector-molecule
source ~/.venvs/vector-molecule/bin/activate
python -m pip install 'ansible==13.8.0' 'molecule==26.12.0' 'molecule-plugins[docker]==26.11.0'
docker info
molecule test -s default
```

Для нового пустого проекта в этой версии каркас создаётся командой `molecule init scenario default`; драйвер задаётся в `molecule/default/molecule.yml`. В этом репозитории сценарий уже создан, повторно инициализировать его не нужно.

Для поддержки Oracle Linux в роль добавлена ветка установки RPM. Её параметры `vector_rpm_url` и `vector_rpm_sha256` находятся в `defaults/main.yml`; SHA-256 сверена с [контрольными суммами релиза Vector 0.50.0](https://github.com/vectordotdev/vector/releases/tag/v0.50.0). Установка DEB сохранена. Минимальные факты собираются самой ролью, если вызывающий play отключил сбор фактов.

Повторное применение роли дало `changed=0` на обоих узлах. В `verify.yml` проверяются установленная версия, валидность файла конфигурации, работа и автозапуск службы. После проверки идемпотентности каждому узлу дописывается уникальная строка в журнал: SELECT в ClickHouse должен вернуть именно эту строку. Наличие старой записи или записи второго узла не считается успехом. Этап verify поэтому намеренно имеет одно изменение на узел.

![Идемпотентность, верификация и итог восьми этапов Docker-сценария](docs/testing/molecule-docker.png)
