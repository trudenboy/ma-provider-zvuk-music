---
title: Провайдер Zvuk Music
description: Документация провайдера Zvuk Music для Music Assistant
---
<img src="/ma-provider-zvuk-music/zvuk-icon.svg" alt="Zvuk Music" style="width: 64px; float: right; margin: 0 0 1rem 1.5rem;" />

[Music Assistant](https://music-assistant.io) поддерживает [Zvuk Music](https://zvuk.com) — российский стриминговый сервис.

Провайдер создан и поддерживается [TrudenBoy](https://github.com/TrudenBoy).

Реализован на основе библиотеки [zvuk-music](https://github.com/trudenboy/zvuk-music) (**неофициальный** клиент Zvuk Music API).

:::caution[Неофициальный провайдер]
Этот провайдер использует неофициальный клиент [Zvuk Music API](https://github.com/trudenboy/zvuk-music) и не аффилирован с компанией [Zvuk](https://zvuk.com) или её владельцами. API может измениться без предупреждения, что может привести к временной неработоспособности провайдера.
:::

:::note[Подписка]
Для полноценной работы всех функций, а так же проигрывания Lossless FLAC необходимо наличие подписки [Zvuk Prime](https://zvuk.com/sub).
Без подписки полноценная работа провайдера не гарантируется.
:::

## Установка

Провайдер распространяется через [Music Assistant Community Catalog](https://github.com/music-assistant/community-catalog) и доступен в Music Assistant 2.11+ (включая beta и nightly).

1. Войдите в Music Assistant под учётной записью администратора и откройте **Настройки → Marketplace**.
2. Включите community catalog: нажмите **Enable** на карточке внизу вкладки **Discover** или **Enable the community catalog** в меню ⋮ и подтвердите предупреждение.
3. Найдите **Zvuk Music** с меткой **Community** на вкладке **Music sources** и нажмите **Add** (также доступно через **Настройки → Источники музыки → Добавить**).
4. Подтвердите установку и следуйте инструкциям по настройке.

> Если провайдер уже был настроен во встроенной версии Music Assistant, после обновления он автоматически установится из community catalog с сохранением настроек — даже если сам каталог выключен.

## Возможности

| Функция | Поддержка |
|:--------|:---------:|
| Исполнители, Альбомы, Треки, Плейлисты | ✅ |
| Поиск по каталогу | ✅ |
| Синхронизация библиотеки (двунаправленная) | ✅ |
| [Рекомендации](/ma-provider-zvuk-music/features/recommendations/) | ✅ |
| [Тексты песен](/ma-provider-zvuk-music/features/lyrics/) | ✅ |
| [Похожие треки / Радио-режим](/ma-provider-zvuk-music/features/similar-tracks/) | ✅ |
| Просмотр каталога (Browse) | ✅ |
| Управление плейлистами (создание, добавление, удаление и изменение порядка треков) | ✅ |
| Максимальное качество | Lossless FLAC (с подпиской) |
| Способ входа | Токен (X-Auth-Token) |

Подробное описание каждой возможности — в разделе **[Возможности](/ma-provider-zvuk-music/features/recommendations/)** в боковом меню.

## Настройка

Для подключения необходим X-Auth-Token аккаунта Zvuk Music.

Инструкция по получению токена и описание всех параметров — на странице [Настройка](/ma-provider-zvuk-music/configuration/).

## Известные проблемы

- X-Auth-Token может истечь и потребовать повторного ввода
- Ошибки HTTP 418 / ServicePipe требуют Music Assistant 2.11+ и провайдера 1.8.14+ (`zvuk-music>=0.6.4`), а также отключения VPN/блокировщиков для `zvuk.com`

Полный список — на странице [Известные проблемы](/ma-provider-zvuk-music/known-issues/).
