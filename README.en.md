<p align="center"><img src="assets/banner.svg" alt="ege-trainer-bot banner" width="100%"></p>

<p align="center">🌐 <a href="README.en.md">English</a> · <a href="README.md">Русский</a></p>

<h1 align="center">EGE Informatics Trainer</h1>

<p align="center">A Telegram trainer for the Russian Unified State Exam (EGE) in computer science: task generation by topic, hints, step-by-step explanations, and saved progress — without an LLM.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/Telegram-Bot-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram Bot">
  <img src="https://img.shields.io/badge/SQLite-progress-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/self--hosted-Linux%20%2F%20WSL-555555?style=flat-square" alt="Self-hosted, Linux / WSL">
  <img src="https://img.shields.io/github/stars/FoxCoderGit/ege-trainer-bot?style=flat-square" alt="GitHub stars">
</p>

A Russian-language Telegram trainer with deterministic task generators,
step-by-step explanations, hints, review topics, and saved progress. No LLM
or model API access is required: tasks, answers, and solution steps are
generated locally and reproducibly (the generators support a seed).

> This is a practice tool, not an official examination service.
> The program covers selected task families, not the whole exam.

## Features

| Feature | Description |
| --- | --- |
| Task generation | Deterministic, seedable generators by curriculum topic |
| Topics | Fano coding, truth tables, binary algorithms, counting programs, combinatorics, audio and image size calculations |
| Hints and explanations | Step-by-step guided steps for every task |
| Review | Review topics based on progress |
| Progress | Unfinished tasks and review state are stored in SQLite |
| No LLM | No external models or model API keys |
| Access | Owner-only mode (`PUBLIC_ACCESS=false`) or public access |
| Backups | A separate `backup.py` module for database backups |

## How it works

```mermaid
flowchart LR
    U[Student in Telegram] <--> T[Bot API transport<br/>ege/telegram.py]
    T <--> A[Dialogue state and rendering<br/>ege/app.py · ege/ui.py]
    A <--> G[Task generators<br/>ege/exam.py · ege/tasks.py]
    A <--> DB[(SQLite: progress,<br/>unfinished tasks, review<br/>ege/db.py)]
```

## Quick start

Python 3.11+ is required (Linux is recommended).

### Checking without Telegram

```sh
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
```

The tests use a fake Telegram API and temporary / in-memory SQLite
databases, so a real bot and token are not needed for them. The pure
generators and offline tests can be used independently of the bot.

### Running your own bot

```sh
cp .env.example .env
# Fill in BOT_TOKEN with the token of your own bot from BotFather.
python bot.py --whoami
# Send the bot /id, stop the process, and put your numeric ID in OWNER_ID.
python bot.py
```

## Configuration

Settings are defined in `.env` (the template is `.env.example`). No secrets
are included in the repository: the token is created by you in BotFather and
stored only in your `.env`.

| Parameter | Purpose |
| --- | --- |
| `BOT_TOKEN` | The token of your bot from BotFather |
| `OWNER_ID` | Your numeric Telegram ID (found with the `/id` command in `--whoami` mode); a normal run requires a non-zero owner ID |
| `PUBLIC_ACCESS` | `false` — the bot is owner-only (recommended); public access is enabled explicitly |
| Time zone | UTC by default in the public template — set your own IANA time zone |

The normal runner uses a Linux process lock (`fcntl`), so the service must
run on Linux or in WSL. Optional advanced Telegram formatting features
depend on which Bot API capabilities are available to your bot.

## Architecture

| Module | Purpose |
| --- | --- |
| `ege/exam.py`, `ege/tasks.py` | Seedable generators, answers, and step-by-step explanations |
| `ege/app.py`, `ege/ui.py` | Interaction state machine and rendering |
| `ege/db.py` | SQLite: progress, unfinished tasks, review state |
| `ege/telegram.py` | Bot API transport |
| `backup.py` | Database backups |

Details are in the [full Russian guide](docs/guide.ru.md).

## More projects by FoxCoderGit

- [AstraGram](https://github.com/FoxCoderGit/AstraGram) — an unofficial Telegram client for Android with Python plugins and video downloading via yt-dlp.
- [telegram-message-archiver](https://github.com/FoxCoderGit/telegram-message-archiver) — a Telegram Business bot that saves deleted and edited private messages to SQLite.
- [video-downloader-bot](https://github.com/FoxCoderGit/video-downloader-bot) — a self-hosted video download bot via yt-dlp.
- [waveform-lab](https://github.com/FoxCoderGit/waveform-lab) — an offline editor for Telegram-style voice message waveforms.
