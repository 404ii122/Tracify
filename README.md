# Trackify 1.2

A modern Windows desktop MP3 player inspired by Spotify, built for your local music library with custom mashup transitions, artist discographies, synced lyrics, and account synchronization.

## What's New in 1.2
- **Redesigned Player Bar:** Sleek Spotify-style bottom control bar with album cover preview, volume slider, queue button, and quick Lyrics toggle (microphone icon).
- **Artists & Discography (Beta):** Automatically fetch and locally cache artist profiles, avatars, and discographies via Deezer/iTunes APIs or by pasting a Deezer artist link. Supports exporting and importing local artist packs. *(Currently in active development — minor bugs may occur).*
- **Synced & Static Lyrics:** View and edit static lyrics for free, or unlock real-time synced karaoke lyrics (`.lrc`) powered by [LRCLIB](https://lrclib.net) with Premium or Extra.
- **10-Band Pro Equalizer:** Free 3-band basic EQ at the top, plus a detailed 10-band frequency equalizer (`60 Hz – 16 kHz`) with genre presets unlocked in Premium and Extra.
- **Custom Mashup Transitions (Beta):** Set exact crossfade transition points between two tracks with quick 5-second previews.

## Features
- **Local Library Management:** Import local MP3 files, create playlists, manage favorites, edit track metadata, and set cover art.
- **OAuth Sign-In:** Sign in securely with your **GitHub** or **Google** account to link your profile ID and manage subscriptions (or use as `Guest #0`).
- **Integrated Workspace:** Seamless navigation between Library, Search, Artists, Account, Settings, and Mashup Mix inside a single window.
- **Bilingual Interface:** Full support for English and Russian (`EN` / `RU`).

## Getting Started
1. Download and run `Trackify.exe` (no Python installation required).
2. Click **+ Add MP3** to import your local music.
3. Sign in via **GitHub** or **Google** in the Account tab to unlock subscription features, Pro EQ, Synced Lyrics, and Mashup Transitions.

## Subscriptions & Add-ons
Trackify does not include a licensed streaming catalogue; it plays your own local audio files.
- **Trackify Premium:** `200₽ / 250 Stars` (1 mo) · `600₽ / 750 Stars` (3 mos) · `1500₽ / 2000 Stars` (1 yr)
- **Trackify Extra:** `400₽ / 450 Stars` (1 mo) · `800₽ / 950 Stars` (3 mos) · `1700₽ / 2200 Stars` (1 yr)
- **Mashup Transitions (Beta — Lifetime Add-on):** Free 30-day trial or `50₽ / 50 Stars` forever (also included in Premium & Extra). *Sold as-is while in active development; minor bugs may be present.*
- To purchase a license key or report a bug, contact via Telegram: [t.me/iii122](https://t.me)

## Privacy & Licenses
- App settings, playlists, cached artist cards, and profile data are stored locally in `%APPDATA%\Trackify`.
- Web search opens Google Search in your default browser.
- See `PRIVACY ENG.txt` / `PRIVACY RU.txt` and the `licenses/` folder for details.

---

# Русский

**Trackify 1.2** — современный десктопный MP3-плеер для Windows в стиле Spotify для вашей локальной медиатеки с карточками и дискографиями артистов, синхронными текстами песен, Pro-эквалайзером и кастомными мэшап-переходами.

## Что нового в 1.2
- **Обновлённый хотбар плеера:** современная нижняя панель управления в стиле Spotify с обложкой трека, ползунком громкости, очередью и быстрой кнопкой текста песни (иконка микрофона).
- **Исполнители и дискография (Бета):** автоматическая загрузка и локальное кэширование карточек артистов, аватарок и дискографий через Deezer/iTunes API или по прямой ссылке на артиста. Поддержка экспорта и импорта локальных паков артистов. *(Функция находится на стадии активной разработки — возможны незначительные баги).*
- **Тексты песен и синхронизация:** бесплатный просмотр и редактирование обычного текста, а также синхронизированный караоке-текст с таймкодами (`.lrc`) через [LRCLIB](https://lrclib.net) по подписке Premium и Extra.
- **10-полосный Pro-эквалайзер:** бесплатный базовый 3-полосный эквалайзер сверху и подробный 10-полосный эквалайзер по частотам (`60 Гц – 16 кГц`) с пресетами для подписчиков Premium и Extra.
- **Кастомные мэшап-переходы (Бета):** настройка точного момента сведения двух треков с плавным перетеканием громкости и быстрой предпрослушкой за 5 секунд до стыка.

## Основные возможности
- **Медиатека и треки:** добавляйте свои MP3-файлы, создавайте плейлисты, отмечайте любимые треки, редактируйте метаданные и обложки.
- **Вход через GitHub и Google:** привязывайте свой аккаунт для сохранения профиля, ID и активации подписок (или пользуйтесь в режиме `Гость #0`, при выходе статус сбрасывается автоматически).
- **Единое окно:** встроенные разделы «Моя музыка», «Поиск», «Исполнители (бета)», «Аккаунт», «Настройки» и «Мэшап-переход» без лишних всплывающих окон.
- **Два языка:** полная поддержка русского и английского интерфейсов (`RU` / `EN`).

## Начало работы
1. Скачайте и запустите `Trackify.exe` (установка Python не требуется).
2. Нажмите **+ Добавить MP3**, чтобы загрузить музыку с компьютера.
3. Войдите через **GitHub** или **Google** в разделе «Аккаунт», чтобы активировать подписку или пробный доступ.

## Подписки и аддоны
Trackify не содержит встроенного стримингового каталога и работает с вашими локальными аудиофайлами.
- **Trackify Premium:** `200₽ / 250 Stars` (1 мес.) · `600₽ / 750 Stars` (3 мес.) · `1500₽ / 2000 Stars` (1 год)
- **Trackify Extra:** `400₽ / 450 Stars` (1 мес.) · `800₽ / 950 Stars` (3 мес.) · `1700₽ / 2200 Stars` (1 год)
- **Мэшап-переход (Бета — навсегда):** бесплатный триал на 30 дней или `50₽ / 50 Stars` навсегда (также входит в подписки Premium и Extra). *Функция находится в стадии разработки, поэтому могут встречаться незначительные баги.*
- Приобрести ключ активации или сообщить об ошибке можно в Telegram: [t.me/iii122](https://t.me)

## Конфиденциальность и лицензии
- Настройки, плейлисты, кэш карточек артистов и данные профиля хранятся локально в `%APPDATA%\Trackify`.
- Поиск в интернете открывает Google Search в браузере по умолчанию.
- Подробности — в файлах `PRIVACY RU.txt`, `PRIVACY ENG.txt` и папке `licenses/`
