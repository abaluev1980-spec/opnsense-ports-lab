# Сборка двух портов в OPNsense 26.7

Задание: в GitHub Actions с помощью образа [vmactions/opnsense-vm](https://github.com/vmactions/opnsense-vm) собрать в OPNsense 26.7 amd64 два порта из дерева FreeBSD Ports — `security/sudo` и `sysutils/tmux`, сформировать из них собственный репозиторий командой `pkg repo` и приложить архив репозитория к GitHub Release.

Работа ведётся с Linux. Локальная VM OPNsense не требуется: сборка выполняется в `vmactions/opnsense-vm` внутри GitHub Actions, а `pkg repo` и упаковка архива — в отдельном workflow внутри той же среды OPNsense.

## 1. Порты и среда

| Origin порта | Пакет | Назначение | Команда проверки |
| --- | --- | --- | --- |
| `security/sudo` | `sudo` | Выполнение команд от имени другого пользователя | `sudo -V` |
| `sysutils/tmux` | `tmux` | Терминальный мультиплексор | `tmux -V` |

Сборка выполняется официальными инструментами OPNsense (`opnsense/tools`), которые сами обновляют дерево портов. Конфигурация рассчитана на OPNsense Community Edition 26.7 amd64 (база FreeBSD 15.1). Фактические версии фиксируются в журнале и в `BUILD-INFO.txt`.

## 2. Файлы проекта

| Путь | Назначение |
| --- | --- |
| `.github/workflows/build-sudo.yml` | Ручной запуск VM, сборка `security/sudo`, выгрузка пакета в артефакт |
| `.github/workflows/build-tmux.yml` | Ручной запуск VM, сборка `sysutils/tmux`, выгрузка пакета в артефакт |
| `.github/workflows/repo-release.yml` | Скачивание артефактов, генерация `pkg repo`, упаковка и публикация в Release |
| `.gitattributes` | Окончания строк LF для YAML и скриптов |
| `.gitignore` | Исключение временных каталогов и артефактов из Git |

Первые два workflow запускаются вручную (`workflow_dispatch`) и собирают пакеты. Третий workflow запускается вручную или по тегу (`lab-26.7-v*`), забирает готовые `.pkg` файлы и формирует итоговый репозиторий.

## 3. Пробный запуск сборки портов

На вкладке **Actions**:

1. **Build - sudo** → **Run workflow**, ветка `main`.
2. **Build - tmux** → **Run workflow**, ветка `main`.

| Этап | Что искать в журнале |
| --- | --- |
| Запуск VM | `OPNsense: 26.7`, `FreeBSD 15.1-... amd64` |
| Клонирование tools | `git clone https://github.com/opnsense/tools` |
| Обновление Ports | `make update` в `/usr/tools`, SHA коммита дерева Ports |
| Сборка | `make ports PORTSLIST="security/sudo"` (или `sysutils/tmux`) |
| Выгрузка | Артефакт `opnsense-sudo-package` / `opnsense-tmux-package` |

После успешных прогонов скачать оба артефакта со страницы прогонов (они понадобятся для отчета).

## 4. Сборка репозитория и публикация GitHub Release

Поскольку локальная ОС — Linux, запустить FreeBSD-утилиту `pkg repo` напрямую нельзя. Поэтому сборка репозитория выполняется в отдельном workflow `repo-release.yml` внутри OPNsense VM.

1. Запустите workflow **Repo and release** вручную (Actions → Repo and release → Run workflow). 
2. Внутри VM скачаются артефакты `sudo` и `tmux`, выполнится `pkg repo`, создастся файл `BUILD-INFO.txt`, и всё это упакуется в `opnsense-26.7-amd64-pkg-repo.tar.gz`.
3. Скачайте этот архив из артефактов прогона (для отчета).
4. Создайте тег и отправьте его, чтобы опубликовать релиз:
   ```bash
   git tag -a lab-26.7-v1.0.0 -m "OPNsense 26.7 ports laboratory release"
   git push origin lab-26.7-v1.0.0
