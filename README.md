<div align="center">

<img src="https://raw.githubusercontent.com/anime-dlp/anime-dlp-desktop/main/src/anime_dlp_desktop/assets/icons/io.github.alttux.AnimeDlp.png" width="96" alt="anime-dlp logo" />

# anime-dlp

**Кроссплатформенная экосистема с открытым исходным кодом для поиска, онлайн-просмотра и скачивания аниме с плеера Kodik**

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/anime-dlp/core/blob/main/LICENSE.txt)
[![Platforms](https://img.shields.io/badge/Platforms-Linux%20%7C%20macOS%20%7C%20Windows%20%7C%20iOS%20%7C%20iPadOS-blue.svg)](#-%D0%BA%D1%80%D0%BE%D1%81%D1%81%D0%BF%D0%BB%D0%B0%D1%82%D1%84%D0%BE%D1%80%D0%BC%D0%B5%D0%BD%D0%BD%D0%BE%D1%81%D1%82%D1%8C-%D0%B8-%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82%D1%8B)
[![Stack](https://img.shields.io/badge/Stack-Python%20%7C%20GTK4%20%2B%20libmpv%20%7C%20SwiftUI%20%2B%20AVKit-purple.svg)](#-%D0%B0%D1%80%D1%85%D0%B8%D1%82%D0%B5%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D1%8D%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%8B)

Смотрите аниме без рекламы и браузерных вкладок, скачивайте целые сезоны на высокой скорости
и продолжайте просмотр с той же секунды на Linux, Windows, Mac, iPhone, iPad или домашнем сервере.

</div>

---

## ✨ Ключевые фишки и функционал

### ▶️ Продуманный онлайн-плеер
- **Без рассыпаний и фризов**: плеер отдаёт приоритет прямому MP4-потоку с HTTP Range вместо проблемных HLS-сегментов (с автоматическим откатом на HLS, если прямой файл недоступен).
- **Пропуск заставки**: кнопка **«Пропустить заставку»** автоматически появляется в моменты опенинга и эндинга по таймкодам Kodik.
- **Выбор качества и озвучки**: переключение между **360p / 480p / 720p** и всеми доступными студиями озвучки или субтитрами (выбранная озвучка запоминается для каждого тайтла).
- **Память прогресса и автоотметка**: позиция просмотра сохраняется каждые несколько секунд, а серия автоматически отмечается просмотренной по достижении **90%** длительности.
- **Мгновенное переключение серий**: ссылка на следующую серию предзагружается в фоне ещё во время просмотра текущей.
- **Удобное управление**: горячие клавиши на десктопе (`Space`/`K` — пауза, `←`/`→` — перемотка на 10с, `↑`/`↓` — громкость, `F` — полный экран, `M` — звук, `N`/`P` — следующая/предыдущая серия, `Esc`), а на Apple — **Picture-in-Picture** и управление с экрана блокировки / **Control Center**.

### ⚡ Быстрое скачивание с докачкой
- **Многопоточная HTTP Range-загрузка**: файл режется на адаптивные фрагменты и качается параллельно в несколько потоков.
- **Честная докачка с места обрыва**: прогресс пишется в `.part` + `.part.json`, поэтому обрыв связи, отмена или перезапуск приложения не сбрасывают уже скачанные мегабайты.
- **Поддержка пакетной загрузки**: можно скачать одну серию, отметить нужные серии, забрать весь сезон целиком или фильм.
- **Автоматический fallback на HLS**: если CDN отдаёт только плейлист, скачивание прозрачно переходит на `ffmpeg`.
- **Доступ к файлам на iOS и iPadOS**: все скачанные серии сразу доступны в стандартном приложении **«Файлы»**.

### 🧭 Каталог, поиск и библиотека
- **4 раздела интерфейса**:
  - **Главное** — популярные тайтлы по рейтингу **Shikimori** с бесконечной прокруткой.
  - **Категории** — **19 жанров** с собственными встроенными обложками (не требуют загрузки из сети).
  - **Избранное** — работает мгновенно и офлайн, автоматически группируя аниме по статусу: **«Просмотрено»**, **«Начато»**, **«Не начато»**.
  - **Поиск** — живой поиск по названию (включая кириллицу) с автоподгрузкой карточек.
- **Подробная карточка аниме**: постер, оригинальное название, рейтинг и голоса Shikimori, студия, год, сезон, возрастной рейтинг, жанры, описание и блок **связанных аниме** для удобного перехода по сезонам, фильмам и OVA франшизы.

### 🎨 Персонализация и сохранность данных
- **Темы и цветовые палитры**: системная, светлая и тёмная темы + встроенные палитры (**Gruvbox**, **Catppuccin**, **Monokai**, **Tokyo Night**, **LGBTQ**), адаптирующиеся под светлый и тёмный режим.
- **Полный бэкап в один JSON-файл**: экспорт и импорт всех настроек, избранного со статусами, истории просмотра с точными позициями, выбранных озвучек и токена — прогресс можно свободно переносить между Linux, Windows, macOS и iOS.

---

## 🌍 Кроссплатформенность и клиенты

Главная идея **anime-dlp** — нативный опыт и максимальная производительность на каждой платформе при единой бизнес-логике:

| Клиент | Платформы | Стек и движок | Фишки платформы | Форматы поставки |
|--------|-----------|---------------|-----------------|-------------------|
| **[anime-dlp-apple](https://github.com/anime-dlp/anime-dlp-apple)** | **macOS 26+**, **iOS 26+**, **iPadOS 26+** | **SwiftUI (Liquid Glass)** + **AVKit** + встроенный **Python 3.14 (`PythonKit`)** | **Apple Handoff** (начал на Mac — продолжил на iPhone/iPad с той же секунды), **Picture-in-Picture**, **Now Playing / Control Center**, приложение «Файлы» на iOS | `.dmg` (Apple Silicon), Homebrew Cask, unsigned `.ipa` |
| **[anime-dlp-desktop](https://github.com/anime-dlp/anime-dlp-desktop)** | **Linux**, **macOS**, **Windows** | **GTK4 + libadwaita** + **libmpv** | Аппаратное декодирование `libmpv` через OpenGL (`Gtk.GLArea`) с автооткатом на программный рендер, горячие клавиши, кастомные палитры | **Flatpak** (Linux), `.dmg` / Homebrew Cask (macOS), **`.exe` установщик** (Windows x64 без прав администратора) |
| **[core](https://github.com/anime-dlp/core)** | **Linux**, **macOS**, **Windows**, **серверы / NAS** | **100% pure-Python** ядро `anime_dlp.core` + **CLI (`rich`)** | Интерактивный терминальный UI с таблицами и прогресс-барами, логирование в файл (`--logging`) для домашнего сервера | Homebrew (`anime-dlp-cli`), `.whl` / `.tar.gz`, `pip` |

> **Всё включено из коробки**: готовые сборки для Linux (Flatpak), Windows (`.exe`), macOS (`.dmg`) и iOS/iPadOS (`.ipa`) уже содержат встроенный Python-рантайм, плеер и `ffmpeg` (там, где он нужен для HLS) — ничего дополнительно настраивать не нужно.

---

## 📸 Скриншоты

<p align="center">
  <img src="https://raw.githubusercontent.com/anime-dlp/anime-dlp-desktop/main/docs/screenshots/screenshot_1.png" width="49%" alt="Главное — каталог по рейтингу Shikimori" />
  <img src="https://raw.githubusercontent.com/anime-dlp/anime-dlp-desktop/main/docs/screenshots/screenshot_2.png" width="49%" alt="Категории — 19 жанров со встроенными обложками" />
  <img src="https://raw.githubusercontent.com/anime-dlp/anime-dlp-desktop/main/docs/screenshots/screenshot_7.png" width="49%" alt="Страница аниме с метаданными Shikimori" />
  <img src="https://raw.githubusercontent.com/anime-dlp/anime-dlp-desktop/main/docs/screenshots/screenshot_8.png" width="49%" alt="Выбор озвучки и серий" />
</p>

---

## 🚀 Быстрая установка

### 🍎 macOS, iOS и iPadOS

- **macOS (Homebrew)**:
  ```bash
  brew tap anime-dlp/tap
  brew trust anime-dlp/tap

  # Нативный SwiftUI-клиент (Apple Silicon, macOS 26+):
  brew install --cask --no-quarantine anime-dlp/tap/anime-dlp

  # Или кроссплатформенный GTK4-клиент:
  brew install --cask --no-quarantine anime-dlp/tap/anime-dlp-desktop

  # Или CLI-утилита (+ ffmpeg):
  brew install anime-dlp/tap/anime-dlp-cli
  ```
- **macOS (`.dmg`) и iOS / iPadOS (`.ipa`)**: готовые сборки публикуются во вкладке **Releases** у [anime-dlp-apple](https://github.com/anime-dlp/anime-dlp-apple/releases) (`.ipa` устанавливается через AltStore, SideStore, Sideloadly или TrollStore) и [anime-dlp-desktop](https://github.com/anime-dlp/anime-dlp-desktop/releases).

### 🐧 Linux (Flatpak)

Автономный пакет включает Python, GTK4, libadwaita, `libmpv` и `ffmpeg`:

```bash
# Скачайте anime-dlp-desktop-*.flatpak из Releases anime-dlp-desktop
flatpak install --user anime-dlp-desktop-*.flatpak
flatpak run io.github.alttux.AnimeDlp
```

### 🪟 Windows

Скачайте установщик **`AnimeDlp-Desktop-Windows-*-x64-Setup.exe`** со страницы [Releases](https://github.com/anime-dlp/anime-dlp-desktop/releases) — он уже включает `libmpv` и `ffmpeg` и ставится для текущего пользователя без прав администратора.

### 💻 CLI (Python 3.12+)

```bash
pip install "git+https://github.com/anime-dlp/core.git"
anime-dlp
```

---

## 🧱 Архитектура экосистемы

Вся бизнес-логика вынесена в единое **100% pure-Python ядро** (`anime-dlp/core`) без нативных зависимостей. Благодаря этому оно одинаково работает в терминале, внутри сборок для Linux/Windows/macOS на GTK4 и прямо внутри SwiftUI-приложения на iPhone через `Python.xcframework`:

```text
                       ┌─────────────────────────────┐
                       │       anime-dlp/core        │
                       │  Kodik API · Shikimori      │
                       │  Многопоточный Downloader   │
                       │  PlaybackSource · Prefetch  │
                       │  Избранное · История · Бэкап │
                       └──────────────┬──────────────┘
                                      │
          ┌───────────────────────────┼───────────────────────────┐
          ▼                           ▼                           ▼
┌───────────────────┐     ┌───────────────────────┐     ┌───────────────────┐
│   CLI (`rich`)    │     │   anime-dlp-desktop   │     │  anime-dlp-apple  │
│  Терминал / NAS   │     │  GTK4 + libadwaita    │     │  SwiftUI + AVKit  │
│                   │     │  + libmpv (OpenGL)    │     │  + Handoff + PiP  │
└───────────────────┘     └───────────────────────┘     └───────────────────┘
```

---

## 📄 Лицензия и обратная связь

- Все проекты организации распространяются под открытой лицензией **[MIT](https://github.com/anime-dlp/core/blob/main/LICENSE.txt)**.
- Нашли баг или хотите предложить идею? Создайте issue в нужном репозитории:
  - [Ядро и CLI (`core`)](https://github.com/anime-dlp/core/issues)
  - [Desktop-клиент (`anime-dlp-desktop`)](https://github.com/anime-dlp/anime-dlp-desktop/issues)
  - [Apple-клиент (`anime-dlp-apple`)](https://github.com/anime-dlp/anime-dlp-apple/issues)
