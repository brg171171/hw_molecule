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

## Облегчённый сценарий: Podman и Tox

Сценарий `compatibility` запускает один Debian-контейнер через драйвер `molecule-podman`. Он использует настоящие задачи установки роли из `tasks/install.yml`, исходный шаблон `templates/vector.yaml.j2` и бинарник Vector из проверенного DEB. При повторном converge изменений быть не должно. В verify проверяются версия, валидность YAML и фактические параметры источника и назначения. Службу systemd и внешнюю БД в этом сценарии намеренно не поднимаем: их уже проверяет `default`.

![Проверка роли внутри Podman](docs/testing/podman-verify.png)

Файлы `tox.ini` и `tox-requirements.txt` адаптированы из [примера Нетологии](https://github.com/netology-code/mnt-homeworks/tree/MNT-video/08-ansible-05-testing/example). Матрица: Python 3.7 и 3.9 × дистрибутивы Ansible 2.10.7 и 3.0.0. Это версии пакета `ansible`, не четыре разных версии `ansible-core`. Старые зависимости устанавливаются **только в учебном контейнере**, отдельно от современного контроллера Docker-сценария.

Запуск в Ubuntu/WSL из корня репозитория:

```bash
docker run --rm --privileged \
  -v "$PWD:/opt/vector-role" \
  -v vector-hw-tox-venvs:/opt/vector-role/.tox \
  -w /opt/vector-role -it aragast/netology:latest /bin/bash
```

Внутри контейнера:

```bash
tox -l                          # четыре комбинации
tox -e py37-ansible210           # одна комбинация для диагностики
tox                             # полный зачётный прогон всех четырёх
exit
```

Вложенный Podman использует драйвер хранения `vfs`: ему не нужен `/dev/fuse`. Его контейнер использует сеть **внешнего учебного контейнера** и не открывает порты. Тестовые пакеты старого Debian получаются из подписанного снимка репозитория. Все эти настройки ограничены сценарием: не меняйте ради него хранилище Podman, списки APT или системный Python на рабочем компьютере. Если в сети свой доверенный HTTPS-прокси, установите его корневой сертификат в раннере; необязательная переменная `VECTOR_TEST_CA_B64` передаёт публичный сертификат CA в тестовые узлы. В обычной сети она не нужна.

Команда использует привилегированный образ и монтирует рабочую копию на запись. Запускайте только на своей изолированной учебной машине, не монтируйте домашний каталог, SSH-ключи или Docker-сокет. Том `vector-hw-tox-venvs` хранит только окружения Tox и может быть удалён после выхода командой `docker volume rm vector-hw-tox-venvs`.

## Результат и теги для сдачи

| Этап | Результат финального запуска | Тег |
|---|---|---|
| Molecule / Docker | Восемь успешных стадий, включая idempotence и verify. Уникальные события от обеих систем найдены в ClickHouse. | [1.1.0](https://github.com/brg171171/hw_molecule/tree/1.1.0) |
| Tox / Podman | Одна команда `tox` завершилась с кодом 0. Все четыре окружения вывели `commands succeeded`; в каждом выполнены idempotence и verify. | [1.2.0](https://github.com/brg171171/hw_molecule/tree/1.2.0) |

![Сводка реального запуска tox внутри aragast/netology:latest](docs/testing/tox-matrix.png)
