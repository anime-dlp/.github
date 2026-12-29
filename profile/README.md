<div align="center">

<img src="https://raw.githubusercontent.com/anime-dlp/anime-dlp-desktop/main/src/anime_dlp_desktop/assets/icons/io.github.alttux.AnimeDlp.png" width="96" alt="anime-dlp logo" />

# anime-dlp

**Кроссплатформенная экосистема с открытым исходным кодом для поиска, онлайн-просмотра и скачивания аниме с плеера Kodik**

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/anime-dlp/core/blob/main/LICENSE.txt)
[![Platforms](https://img.shields.io/badge/Platforms-Linux%20%7C%20macOS%20%7C%20Windows%20%7C%20iOS%20%7C%20iPadOS-blue.svg)](#%D0%BA%D0%B0%D0%BA%D0%BE%D0%B9-%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82-%D0%B2%D1%8B%D0%B1%D1%80%D0%B0%D1%82%D1%8C)
[![Stack](https://img.shields.io/badge/Stack-Python%20%7C%20GTK4%20%2B%20libmpv%20%7C%20SwiftUI%20%2B%20AVKit-purple.svg)](#%D0%B0%D1%80%D1%85%D0%B8%D1%82%D0%B5%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D1%8D%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%8B)

Смотрите аниме без рекламы и браузерных вкладок, скачивайте целые сезоны на высокой скорости
и продолжайте просмотр с той же секунды на компьютере, телефоне или планшете.

</div>

---

## ✨ Почему anime-dlp?

- **🚫 Никакой рекламы и лишних вкладок** — быстрые нативные и десктопные клиенты вместо тяжёлых сайтов.
- **🧭 Удобный каталог и поиск** — рейтинг **Shikimori** с бесконечной прокруткой на главной, **19 жанров** со встроенными обложками, живой поиск и карточки со всей информацией: студия, год, сезон, рейтинг, описание и **связанные тайтлы франшизы** (сезоны, фильмы, OVA).
- **🎙️ Все озвучки и субтитры в одном месте** — переключайте студии озвучки и субтитры с отображением числа доступных серий; приложение запоминает ваш выбор для каждого тайтла.
- **▶️ Плавный онлайн-плеер**:
  - Выбор качества (**360p / 480p / 720p**), пропуск опенинга и эндинга одной кнопкой (**«Пропустить заставку»** по таймкодам Kodik).
  - Приоритет прямого MP4-потока с HTTP Range (без артефактов и рассыпаний HLS-сегментов) и автоматический откат на HLS при необходимости.
  - Запоминание точной позиции просмотра и автоотметка серии как просмотренной по достижении 90% длительности.
  - Фоновая предзагрузка ссылки на следующую серию — переключение происходит почти мгновенно.
- **⚡ Быстрое многопоточное скачивание с докачкой**:
  - Загрузка одной серии, выбранного списка, всего сезона или фильма в несколько потоков (`.part` + `.part.json`).
  - При обрыве сети, паузе или перезапуске закачка продолжается ровно с того же места, а не с нуля.
  - Автоматический fallback на HLS через `ffmpeg`, если CDN отдаёт только плейлист.
  - На iOS и iPadOS скачанные файлы сразу появляются в стандартном приложении **«Файлы»**.
- **⭐ Умное «Избранное»** — работает мгновенно даже без интернета и автоматически раскладывает тайтлы по статусу: **«Просмотрено»**, **«Начато»** и **«Не начато»**.
- **🔄 Apple Handoff** — начните смотреть серию на Mac и одним касанием продолжите с той же секунды на iPhone или iPad (и наоборот).
- **🎨 Темы и цветовые палитры** — светлая, тёмная и системная темы, а также встроенные палитры (**Gruvbox**, **Catppuccin**, **Monokai**, **Tokyo Night**, **LGBTQ**).
- **💾 Полный перенос данных в одном JSON** — экспорт и импорт настроек, избранного со статусами, истории просмотров с позициями и выбранных озвучек. Можно легко перенести весь прогресс между устройствами и платформами.
- **📦 Всё включено из коробки** — готовые сборки для Linux, macOS, Windows и iOS/iPadOS уже несут внутри встроенный Python-рантайм и плеер; ничего дополнительно устанавливать не нужно.

---

## 🧩 Какой клиент выбрать?

| Репозиторий | Платформы | Интерфейс и плеер | Особенности | Форматы релиза |
|-------------|-----------|-------------------|-------------|-----------------|
| **[anime-dlp-apple](https://github.com/anime-dlp/anime-dlp-apple)** | **macOS 26+**, **iOS 26+**, **iPadOS 26+** | **SwiftUI (Liquid Glass)** + **AVKit** + **PythonKit** | Picture-in-Picture, **Now Playing / Control Center**, **Apple Handoff**, интеграция с приложением «Файлы» на iOS | `.dmg` (Apple Silicon), Homebrew Cask, unsigned `.ipa` |
| **[anime-dlp-desktop](https://github.com/anime-dlp/anime-dlp-desktop)** | **Linux**, **macOS**, **Windows** | **GTK4 + libadwaita** + **libmpv** | Аппаратное ускорение `libmpv` через OpenGL (`Gtk.GLArea`), горячие клавиши (`Space`/`K`, `F`, `M`, `N`, `P`, стрелки), цветовые палитры | **Flatpak** (Linux), `.dmg` / Homebrew Cask (macOS), **`.exe` установщик** (Windows x64) |
| **[core](https://github.com/anime-dlp/core)** | **Linux**, **macOS**, **Windows**, **серверы** | **CLI (`rich`)** + чисто-Python библиотека `anime_dlp.core` | Интерактивное скачивание из терминала, таблицы и прогресс-бары, логирование в файл (`--logging`) для серверов и NAS | Homebrew (`anime-dlp-cli`), `.whl` / `.tar.gz`, `pip` |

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
- **macOS (`.dmg`) и iOS / iPadOS (`.ipa`)**: готовые архивы доступны во вкладке **Releases** у [anime-dlp-apple](https://github.com/anime-dlp/anime-dlp-apple/releases) (для iOS `.ipa` подходит AltStore, SideStore, Sideloadly или TrollStore) и [anime-dlp-desktop](https://github.com/anime-dlp/anime-dlp-desktop/releases).

### 🐧 Linux (Flatpak)

Самый простой способ — пакет включает Python, GTK4, libadwaita, `libmpv` и `ffmpeg`:

```bash
# Скачайте anime-dlp-desktop-*.flatpak из Releases anime-dlp-desktop
flatpak install --user anime-dlp-desktop-*.flatpak
flatpak run io.github.alttux.AnimeDlp
```

### 🪟 Windows

Скачайте автономный установщик **`AnimeDlp-Desktop-Windows-*-x64-Setup.exe`** со страницы [Releases](https://github.com/anime-dlp/anime-dlp-desktop/releases) — он уже включает `libmpv` и `ffmpeg`, ставится без прав администратора и готов к работе сразу после запуска.

### 💻 CLI (Python 3.12+)

```bash
pip install "git+https://github.com/anime-dlp/core.git"
anime-dlp
```

---

## 🧱 Архитектура экосистемы

Вся бизнес-логика вынесена в единое **100% pure-Python ядро** (`anime-dlp/core`) без нативных зависимостей. Благодаря этому оно одинаково работает в терминале, внутри Flatpak/Windows/macOS сборок GTK4 и прямо внутри SwiftUI-приложения на iPhone через встроенный `Python.xcframework`:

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
- Нашли ошибку или хотите предложить улучшение? Откройте issue в соответствующем репозитории:
  - [Проблемы ядра и CLI (`core`)](https://github.com/anime-dlp/core/issues)
  - [Проблемы Desktop-клиента (`anime-dlp-desktop`)](https://github.com/anime-dlp/anime-dlp-desktop/issues)
  - [Проблемы Apple-клиента (`anime-dlp-apple`)](https://github.com/anime-dlp/anime-dlp-apple/issues)
