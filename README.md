## ДЗ "Тестирование roles" Борис Горелик

Сценарий `default` устанавливает Vector на две системы и проверяет доставку новых событий в настоящий ClickHouse.

### Ознакомительный запуск роли ClickHouse

В [роли ClickHouse 1.13](https://github.com/AlexeySetevoi/ansible-clickhouse/tree/1.13/molecule/ubuntu_xenial) выполнен `molecule test -s ubuntu_xenial`. На Molecule 26.12.0 сценарий завершился до создания контейнера: современная схема не принимает его поле `verifier.playbooks`.

![](./Снимок3_1.png)

### Полный сценарий: Docker

| Тестовый узел | Что проверяется |
|---|---|
| `ubuntu:latest` | Установка DEB с проверкой SHA-256, YAML-конфигурация, systemd, доставка события |
| `oraclelinux:8` | Установка RPM с проверкой SHA-256, те же проверки |
| `clickhouse/clickhouse-server:24.8-alpine` | Реальная таблица `logs.events` в отдельном контейнере; порт наружу не публикуется |

Для нового пустого проекта в этой версии каркас создаётся командой `molecule init scenario default`; драйвер задаётся в `molecule/default/molecule.yml`.

Для поддержки Oracle Linux в роль добавлена ветка установки RPM. Её параметры `vector_rpm_url` и `vector_rpm_sha256` находятся в `defaults/main.yml`.

Повторное применение роли дало `changed=0` на обоих узлах. В `verify.yml` проверяются установленная версия, валидность файла конфигурации, работа и автозапуск службы.

![](./Снимок3_2.png)

### Облегчённый сценарий: Podman и Tox

Сценарий `compatibility` запускает один Debian-контейнер через драйвер `molecule-podman`. Он использует задачи установки роли из `tasks/install.yml`, исходный шаблон `templates/vector.yaml.j2` и бинарник Vector из проверенного DEB. При повторном converge изменений быть не должно. В verify проверяются версия, валидность YAML и фактические параметры источника и назначения. Службу systemd и внешнюю БД в этом сценарии намеренно не поднимаем: их уже проверяет `default`.

![](./Снимок3_3.png)
![](./Снимок3_4.png)


| Этап | Результат финального запуска | Тег |
|---|---|---|
| Molecule / Docker | Восемь успешных стадий, включая idempotence и verify. Уникальные события от обеих систем найдены в ClickHouse. | [1.1.0](https://github.com/brg171171/hw_molecule/tree/1.1.0) |
| Tox / Podman | Одна команда `tox` завершилась с кодом 0. Все четыре окружения вывели `commands succeeded`; в каждом выполнены idempotence и verify. | [1.2.0](https://github.com/brg171171/hw_molecule/tree/1.2.0) |

![](./Снимок3_5.png)
