# Тестирование Ansible-роли Vector: Molecule и Tox

[Отчёт для сдачи: результаты, команды и скриншоты](TESTING.md).

| Этап | Сценарий | Проверенный тег |
|---|---|---|
| Molecule / Docker | [default](molecule/default): Ubuntu и Oracle Linux 8, systemd и доставка событий в ClickHouse | [1.1.0](https://github.com/brg171171/hw_molecule/tree/1.1.0) |
| Tox / Podman | [compatibility](molecule/compatibility): установка и проверка конфигурации в четырёх окружениях [tox.ini](tox.ini) | [1.2.0](https://github.com/brg171171/hw_molecule/tree/1.2.0) |

В [docs/testing](docs/testing/) сохранены четыре скриншота: ознакомительный запуск сторонней роли ClickHouse, результат Docker-сценария, проверка внутри Podman и итог матрицы Tox.
