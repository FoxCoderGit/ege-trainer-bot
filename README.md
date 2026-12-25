<p align="center"><img src="assets/banner.svg" alt="ege-trainer-bot banner" width="100%"></p>

<p align="center">🌐 <a href="README.en.md">English</a> · <a href="README.md">Русский</a></p>

<h1 align="center">EGE Informatics Trainer</h1>

<p align="center">Тренажёр ЕГЭ по информатике в Telegram: генерация задач по темам, подсказки, пошаговые объяснения и сохранение прогресса — без LLM.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/Telegram-Bot-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram Bot">
  <img src="https://img.shields.io/badge/SQLite-progress-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/self--hosted-Linux%20%2F%20WSL-555555?style=flat-square" alt="Self-hosted, Linux / WSL">
  <img src="https://img.shields.io/github/stars/FoxCoderGit/ege-trainer-bot?style=flat-square" alt="GitHub stars">
</p>

Русскоязычный Telegram-тренажёр с детерминированными генераторами задач,
пошаговыми объяснениями, подсказками, темами для повторения и сохраняемым
прогрессом. LLM и доступ к API моделей не требуются: задачи, ответы и шаги
решения генерируются локально и воспроизводимо (генераторы поддерживают seed).

> Это инструмент для практики, а не официальный экзаменационный сервис.
> Программа охватывает выбранные семейства задач, а не весь экзамен.

## Возможности

| Возможность | Описание |
| --- | --- |
| Генерация задач | Детерминированные, seedable-генераторы по темам программы |
| Темы | Кодирование Фано, таблицы истинности, двоичные алгоритмы, подсчёт программ, комбинаторика, расчёты объёма аудио и изображений |
| Подсказки и объяснения | Пошаговые guided-шаги к каждой задаче |
| Повторение | Темы для повторения (review) на основе прогресса |
| Прогресс | Незавершённые задачи и состояние повторения хранятся в SQLite |
| Без LLM | Никаких внешних моделей и API-ключей моделей |
| Доступ | Режим только для владельца (`PUBLIC_ACCESS=false`) или публичный доступ |
| Резервные копии | Отдельный модуль `backup.py` для бэкапов базы данных |

## Как это работает

```mermaid
flowchart LR
    U[Ученик в Telegram] <--> T[Bot API transport<br/>ege/telegram.py]
    T <--> A[Состояние диалога и рендеринг<br/>ege/app.py · ege/ui.py]
    A <--> G[Генераторы задач<br/>ege/exam.py · ege/tasks.py]
    A <--> DB[(SQLite: прогресс,<br/>незавершённые задачи, review<br/>ege/db.py)]
```

## Быстрый старт

Требуется Python 3.11+ (рекомендуется Linux).

### Проверка без Telegram

```sh
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
```

Тесты используют фейковый Telegram API и временные / in-memory базы SQLite,
поэтому настоящий бот и токен для них не нужны. Чистые генераторы и офлайн-тесты
можно использовать независимо от бота.

### Запуск своего бота

```sh
cp .env.example .env
# Заполните BOT_TOKEN токеном собственного бота из BotFather.
python bot.py --whoami
# Отправьте боту /id, остановите процесс и укажите свой числовой ID в OWNER_ID.
python bot.py
```

## Конфигурация

Настройки задаются в `.env` (шаблон — `.env.example`). Никакие секреты в
репозиторий не входят: токен создаётся вами в BotFather и хранится только
в вашем `.env`.

| Параметр | Назначение |
| --- | --- |
| `BOT_TOKEN` | Токен вашего бота из BotFather |
| `OWNER_ID` | Ваш числовой Telegram ID (узнаётся командой `/id` в режиме `--whoami`); обычный запуск требует ненулевой ID владельца |
| `PUBLIC_ACCESS` | `false` — бот только для владельца (рекомендуется); публичный доступ включается явно |
| Часовой пояс | В публичном шаблоне по умолчанию UTC — укажите свой IANA timezone |

Обычный runner использует Linux-блокировку процесса (`fcntl`), поэтому сервис
нужно запускать на Linux или в WSL. Опциональные возможности расширенного
форматирования Telegram зависят от того, какие возможности Bot API доступны
вашему боту.

## Архитектура

| Модуль | Назначение |
| --- | --- |
| `ege/exam.py`, `ege/tasks.py` | Seedable-генераторы, ответы и пошаговые объяснения |
| `ege/app.py`, `ege/ui.py` | Конечный автомат взаимодействия и рендеринг |
| `ege/db.py` | SQLite: прогресс, незавершённые задачи, состояние повторения |
| `ege/telegram.py` | Транспорт Bot API |
| `backup.py` | Резервные копии базы данных |

Подробности — в [полном русском руководстве](docs/guide.ru.md).

## Другие проекты FoxCoderGit

- [AstraGram](https://github.com/FoxCoderGit/AstraGram) — неофициальный клиент Telegram для Android с Python-плагинами и загрузкой видео через yt-dlp.
- [telegram-message-archiver](https://github.com/FoxCoderGit/telegram-message-archiver) — Telegram Business-бот, сохраняющий удалённые и изменённые личные сообщения в SQLite.
- [video-downloader-bot](https://github.com/FoxCoderGit/video-downloader-bot) — self-hosted бот загрузки видео через yt-dlp.
- [waveform-lab](https://github.com/FoxCoderGit/waveform-lab) — офлайн-редактор волн голосовых сообщений в стиле Telegram.
