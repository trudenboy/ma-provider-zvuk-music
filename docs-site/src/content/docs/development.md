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
- Docker — опционально, для локального запуска MA (см. [Docker](dev-docker.md))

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

Запускает Music Assistant с актуальным кодом провайдера:

```bash
docker compose -f docker-compose.dev.yml up
# UI: http://localhost:8095
```

Подробнее о локальном окружении — на странице [Docker](dev-docker.md).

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
3. Когда новый `VERSION` оказывается в `dev`, Pipeline запускает тесты, создаёт тег и публикует GitHub Release. Community catalog проверяет новый релиз и в течение часа предлагает обновление на каналах, где он доступен. Текст GitHub Release используется в Marketplace как «What's new».
4. Не меняйте `VERSION` в contributor-PR — файл принадлежит мейнтейнеру.

## Shared Workspace (мульти-провайдер)

Для одновременной разработки нескольких провайдеров с общим MA-сервером:

```bash
# В репозитории ma-provider-tools:
python3 scripts/dev-workspace.py init --dir ~/ma-workspace --all

# Добавить конкретный провайдер в существующий workspace:
python3 scripts/dev-workspace.py add zvuk_music

# Подключить текущий репозиторий к workspace:
./scripts/setup.sh --workspace ~/ma-workspace

# Обновить всё до последних версий:
python3 scripts/dev-workspace.py update --dir ~/ma-workspace

# Запустить MA-сервер:
python3 scripts/dev-workspace.py run --dir ~/ma-workspace

# Статус workspace:
python3 scripts/dev-workspace.py status --dir ~/ma-workspace
```

Workspace использует официальный `music-assistant/server@dev` и общий `.venv` с Python 3.14. Существующие checkout и окружения переиспользуются; старый workspace нужно обновить отдельно.
Каждый провайдер подключается через симлинк в `ma-server/music_assistant/providers/`.

## Debug-логирование

Включите debug-логи для провайдера Zvuk Music в Music Assistant (его логгер — дочерний от логгера Music Assistant, например `music_assistant.zvuk_music`) и для логгера библиотеки `zvuk_music`. В debug-логах доступны:

- имена API-операций, метод и путь запроса (без query-параметров), HTTP-статус, длительность и количество результатов;
- имена GraphQL-операций и ошибки, которые вернул API;
- прогресс синхронизации библиотеки по батчам, количество пропавших элементов, рекомендации, изменения плейлистов и выбор потока;
- статус ответа анти-бот защиты, `x-sp-crid` и безопасное значение `Referer` для диагностики ServicePipe.

Токены, заголовки авторизации, query-параметры, тела ответов и аудио-URL не логируются.

## Устранение неполадок

**Порт 8095 занят**

```bash
lsof -i :8095
kill <PID>
```

## Чеклист E2E

Запускай перед релизом:

- [ ] Провайдер подключается успешно
- [ ] Browse → Zvuk Music открывается, библиотека отображается
- [ ] Поиск треков/исполнителей/альбомов возвращает результаты
- [ ] Трек воспроизводится корректно, перемотка работает
- [ ] Избранные треки синхронизируются в библиотеку
