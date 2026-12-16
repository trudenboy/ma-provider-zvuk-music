---
title: Окружение разработки
description: Настройка окружения разработки, инструменты и рабочий процесс для провайдера Zvuk Music
---

## Требования

- Python 3.14+
- [uv](https://docs.astral.sh/uv/) — `curl -LsSf https://astral.sh/uv/install.sh | sh`
- ffmpeg 8.0+ (для интеграционных тестов MA)
  - macOS: `brew install ffmpeg`
  - Ubuntu: `sudo apt-get install ffmpeg`
- Форк [trudenboy/ma-server](https://github.com/trudenboy/ma-server) (для dev-сервера)

## Установка

```bash
./scripts/setup.sh
```

Перезапускайте после `git pull` — версия моделей MA может измениться.

## Запуск тестов

```bash
# Только unit-тесты (быстро, без MA-сервера)
pytest tests/ -m "not integration"

# Полный набор тестов
pytest tests/

# С отчётом покрытия
pytest --cov=provider --cov-report=html tests/
```

## Ежедневный рабочий процесс

### Наименование веток

```
feat/<описание>       # новый функционал
fix/<описание>        # исправления багов
chore/<описание>      # обслуживание, обновление зависимостей
```

`<описание>` — kebab-case, 2–4 слова. Примеры:
```
feat/radio-mode-support
fix/seek-position-reset
chore/update-deps
```

### Жизненный цикл ветки

```bash
# 1. Создать ветку от dev
git checkout dev && git pull
git checkout -b feat/radio-mode-support

# 2. Разработка + тесты
pytest tests/
pre-commit run --all-files

# 3. PR: feat/* → dev
git push origin feat/radio-mode-support
gh pr create --base dev --title "feat: add radio mode support"

# 4. CI проходит → merge → удалить ветку
git push origin --delete feat/radio-mode-support
```

## Запуск dev-сервера

Запускает Music Assistant с актуальным кодом провайдера (без Docker, изолированно от остальной работы):

```bash
./scripts/dev-server.sh
# UI: http://localhost:8095
```

Требует форк ma-server. Порядок обнаружения:
1. `MA_SERVER_REPO=/path/to/ma-server ./scripts/dev-server.sh`
2. `echo "/path/to/ma-server" > ma-server.repo` (gitignored)
3. Автообнаружение: `../ma-server`, `~/Projects/ma-server`, `~/src/ma-server`, `~/dev/ma-server`

:::note
Dev-сервер занимает порт 8095 — не запускайте `pytest tests/` (с фикстурой mass) одновременно.
:::

## Качество кода

```bash
pre-commit run --all-files
```

Запускает: ruff (lint + format), mypy (проверка типов), codespell.

## Conventional Commits

Используются в истории коммитов и заголовках PR; `CHANGELOG.md` ведётся вручную:
```
feat: add radio mode support
fix: fix seek position reset
chore: update zvuk dependencies
test: add streaming test
```

## Процесс релиза

1. Изменения попадают в `dev` через pull request.
2. Мейнтейнер добавляет в `CHANGELOG.md` блок следующей версии и обновляет `VERSION`.
3. Когда новый `VERSION` оказывается в `dev`, Pipeline запускает тесты, создаёт тег и GitHub Release, а также автоматически синхронизирует интеграционный форк и ветку upstream.
4. Не меняйте `VERSION` в contributor-PR — файл принадлежит мейнтейнеру.

## Debug-логирование

Включите debug-логи для провайдера Zvuk Music в Music Assistant (его логгер — дочерний от логгера Music Assistant, например `music_assistant.zvuk_music`) и для логгера библиотеки `zvuk_music`. В debug-логах доступны:

- имена API-операций, метод и путь запроса (без query-параметров), HTTP-статус, длительность и количество результатов;
- имена GraphQL-операций и ошибки, которые вернул API;
- прогресс синхронизации библиотеки по батчам, количество пропавших элементов, рекомендации, изменения плейлистов и выбор потока;
- статус ответа анти-бот защиты, `x-sp-crid` и безопасное значение `Referer` для диагностики ServicePipe.

Токены, заголовки авторизации, query-параметры, тела ответов и аудио-URL не логируются.

## Устранение неполадок

**`sync-to-fork.yml` падает — истёк FORK_SYNC_PAT**

Обнови PAT (нужны права `contents:write` на `trudenboy/ma-server`) и обнови секрет:

```bash
gh secret set FORK_SYNC_PAT --body "$NEW_PAT" --repo trudenboy/ma-provider-zvuk-music
```

**Порт 8095 занят**

```bash
lsof -i :8095
kill <PID>
```

**`dev-server.sh` не находит форк**

```bash
# Вариант 1: переменная окружения
MA_SERVER_REPO=~/work/ma-server ./scripts/dev-server.sh

# Вариант 2: файл локального переопределения (gitignored)
echo "~/work/ma-server" > ma-server.repo
```

## Чеклист E2E

Запускай перед upstream PR или крупным релизом:

- [ ] Провайдер подключается успешно
- [ ] Browse → Zvuk Music открывается, библиотека отображается
- [ ] Поиск треков/исполнителей/альбомов возвращает результаты
- [ ] Трек воспроизводится корректно, перемотка работает
- [ ] Избранные треки синхронизируются в библиотеку
