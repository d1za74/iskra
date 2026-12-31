<div align="center">
  <img src="docs/images/mark.svg" width="74" height="74" alt="ISKRA logo">
  <h1>ИСКРА / ISKRA 1.1</h1>
  <p><b>Локальная студия коротких видео для Windows<br>Local short-form video studio for Windows</b></p>
  <p><a href="https://github.com/d1za74/iskra/releases/tag/v1.1.0"><b>⬇️ Download ISKRA — Latest Version</b></a></p>
  <p><a href="#ru">Русский</a> · <a href="#en">English</a></p>
</div>

![Windows 10/11 x64](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-2563eb) ![Version 1.1](https://img.shields.io/badge/Version-1.1-ff3978) ![Local processing](https://img.shields.io/badge/Processing-Local-22a06b)

<a id="ru"></a>
## 🇷🇺 Русский

**ИСКРА** — автономная программа для автоматизированного создания коротких видео из записей стримов, фильмов, сериалов и других длинных материалов. Она помогает находить интересные отрезки, создавать монтаж, оформлять субтитры и готовить MP4 для YouTube Shorts, TikTok, Reels и других площадок. Работа с локальными файлами не требует облачных сервисов или API-ключей.

### Два независимых режима

| Возможность | Стримы | Фильмы и сериалы |
|---|---|---|
| Источник | Файлы с ПК; поддержка ссылок на отдельные завершённые общедоступные записи YouTube, Twitch, Kick | Локальные файлы фильмов и серий |
| Поиск | Активность звука и изменения изображения | Диалоги, действие, смешанный режим; паузы и смены планов |
| Компоновка | 5 вариантов: экран целиком, камера сверху, камера снизу, круглая камера, полный кадр с размытым фоном | 4 варианта: весь кадр на фоне, вертикальная обрезка, квадрат, широкий кадр |
| Форматы | 9:16 | 9:16, 1:1, 16:9 |
| Звук и текст | Локальное распознавание речи, редактирование, импорт SRT | Выбор аудиодорожки, встроенных текстовых субтитров или внешнего SRT; Whisper |
| Организация | Отдельный список проектов стримов | Отдельный список фильмов и серий с меткой сезона и серии |

### Интерфейс

**Стримы.** Импорт записи, настройка длительности и количества клипов, оценка активности, выбор компоновки и экспорт.

![Главный экран режима «Стримы»](docs/images/01-streams.png)

**Фильмы и сериалы.** Самостоятельный рабочий режим с поиском сцен, выбором дорожек, форматом кадра и параметрами серии.

![Главный экран режима «Фильмы и сериалы»](docs/images/02-cinema.png)

**Редактор.** Список отрывков, предпросмотр, точные границы, настройки кадра, текста, звука и баннеров, временная шкала активности.

![Редактор клипа из фильма](docs/images/03-editor.png)

![Редактор стрима с круглой камерой](docs/images/05-stream-editor.png)

**Баннеры.** Демонстрационное оформление рекламного изображения, его размера и времени показа.

![Настройка рекламного баннера](docs/images/06-banner.png)

**Экспорт.** Сборка отдельных клипов, серии вариантов и готовых файлов MP4/SRT.

![Экспорт готовых клипов](docs/images/04-export.png)

*Скриншоты — реальный интерфейс сборки 1.1, запущенный в тестовом окружении Linux/Chromium. Демонстрационные материалы созданы из оригинальных иллюстраций программы; это не кадры стороннего кино. Windows-оболочка на этих изображениях не показана.*

### Возможности

#### 1. Импорт и поиск моментов
- Встроенная обработка MP4, MOV, MKV, WebM, AVI, TS, FLV и других поддерживаемых FFmpeg форматов.
- Выбор файла через системный диалог без обязательного копирования оригинала; перетаскивание создаёт локальную копию.
- Импорт по ссылкам на доступные завершённые записи YouTube, Twitch и Kick в режиме стримов (зависит от сети, доступности и правил платформы; не поддерживает закрытые записи и прямой эфир).
- Оценка активности от 0 до 100 на основе изменений громкости и изображения. Настраиваемый порог, число подходящих клипов (до 20 за поиск), приблизительная длительность, выбранный интервал.
- Обход пересекающихся отрезков, шкала активности, ручное создание и удаление клипов, точное редактирование границ. Режим одного отрезка до 180 секунд.

#### 2. Кино и сериалы
- Отдельный алгоритм поиска сцен: диалоговые, динамичные или разные сцены. Учёт пауз, плотности реплик при наличии текста, движения и приблизительных смен планов.
- Возможность исключить заданное количество секунд в начале и конце (заставка и титры) и ограничить анализ выбранным интервалом.
- Поддержка многодорожечных файлов и ручной выбор озвучки; предпочтение русской дорожки при наличии языковой метки.
- Чтение встроенных текстовых субтитров, внешний SRT, принудительное распознавание Whisper. Графические PGS/VobSub не поддерживаются.
- Автоопределение номера сезона/серии по именам вроде `Title.S02E04.mkv`, ручное изменение этих данных, метка `S02E04` в именах экспорта.
- Коррекция начала/конца к ближайшим обнаруженным склейкам; вертикальные, квадратные и горизонтальные клипы.

#### 3. Монтаж, текст и звук
- Вертикальный предпросмотр, прокрутка по записи и клипу, точное редактирование начала/конца и шаг ±1 секунда.
- Ручное выделение встроенной веб-камеры в стриме; регулировка её размера и положения, смещение основного изображения без растягивания.
- Локальное многоязычное распознавание речи на CPU с Whisper Small (whisper.cpp). Русский язык по умолчанию, английский и другие языки, автоматическое определение.
- Редактор слов и таймкодов, выделение текущего слова цветом, настройка расположения и цвета субтитров, предложенный заголовок из текста, ручное редактирование/отключение заголовка.
- Импорт SRT для клипа; для кино — SRT всей записи или встроенная дорожка. Экспорт SRT вместе с готовым клипом. Таймкоды отдельных слов при использовании SRT приблизительные.
- Фильтр нецензурной речи с пользовательским словарём и ручными отметками: оставить оригинал, заглушить, заменить звуковым сигналом или скрыть только в тексте. Проверяйте готовый звук: в предпросмотре слышен исходник, а заглушение затрагивает всю звуковую дорожку на отмеченном интервале.

#### 4. Рекламные баннеры и варианты
- Добавление собственных изображений PNG/JPEG/WebP с сохранением пропорций и прозрачности.
- Перетаскивание баннера в кадре, размер, время появления и длительность показа.
- До 10 вариантов одного момента с изменениями компоновки, начала, субтитров, заголовка, положения баннера, темпа и цветокоррекции. Первый вариант сохраняет текущие настройки.
- Сборка одного выбранного клипа или всей партии. Система не подключается к рекламным сетям и не гарантирует монетизацию.

#### 5. Экспорт и производительность
- MP4: H.264, yuv420p, AAC при наличии звука. 30/60 FPS.
- 9:16: 540×960, 720×1280, 1080×1920; 1:1: 540/720/1080 px; 16:9: 960×540, 1280×720, 1920×1080 (дополнительные форматы доступны в режиме кино).
- Аппаратное кодирование H.264: NVIDIA NVENC, Intel Quick Sync, AMD AMF при доступности совместимого оборудования и кодировщика. Автоматический откат на CPU при неудаче.
- Быстрый и более точный режимы анализа, выбор качества/скорости кодирования. Один проход для анализа звука и движения, кэширование замеров/распознавания, предпросмотр отдельных фрагментов длинного видео.
- Очередь, прогресс, отмена; просмотр и выгрузка MP4/SRT, упаковка экспортов в ZIP, открытие папки результата.
- Автосохранение проектов и работа в области уведомлений Windows; оригиналы вне папки проекта не удаляются при удалении проекта.

### Установка и быстрый старт

**Требования:** Windows 10/11 x64, Microsoft Edge WebView2 Runtime; свободное место под программу, исходные файлы, кэш и результаты. Для локального распознавания речи нужен CPU с AVX2, F16C и FMA. Подходящая GPU не обязательна. Архив полной сборки — около 331 МБ.

1. Скачайте `Iskra-1.1-Windows-x64.zip` из Releases после публикации релиза.
2. Распакуйте папку `Iskra` целиком в доступное для записи место. Не оставляйте только EXE: рядом должны быть `core` и `WebView2Loader.dll`.
3. Запустите `Искра.exe`. Установите WebView2 Runtime с сайта Microsoft, если программа его запросит.
4. Выберите нужный режим и свой файл/разрешённую запись. Настройте поиск, нажмите «Найти моменты» или «Найти сцены».
5. Проверьте результат, настройте кадр, текст и звук, нажмите «Собрать MP4» либо «Собрать все».
6. Готовые файлы: «Экспорт» → «Открыть папку».

Python, FFmpeg, Deno и модель распознавания входят в полную сборку. Для обновления 1.0 закройте программу полностью и скопируйте содержимое каталога `Iskra` из `Iskra-1.1-Update.zip` поверх существующей установки, подтвердив замену файлов. Сохраните папку `Projects` и исходники. Проекты 1.0 доступны в режиме стримов.

### Технологии и проверка сборки

- Python 3.12, локальный HTTP-интерфейс на `127.0.0.1`, HTML/CSS/JavaScript, C++ Win32 + WebView2.
- FFmpeg/FFprobe, whisper.cpp, Whisper Small, yt-dlp, Deno. Сторонние лицензии и сведения о компонентах находятся в `core/licenses/`.
- В релизной проверке 1.1 прошёл 21 автоматический тест в Linux; оба режима проверены в Chromium. На минутном H.264 720p/30 FPS тесте медиана времени анализа звука и движения без кэша — 1,30 с против 1,84 с в 1.0 (~29% быстрее). Это не измерение полного процесса нарезки: распознавание речи и экспорт не включены.
- Windows-оболочка собрана кросс-компилятором; полная проверка 1.1 на Windows, реальном GPU и загрузке с живых платформ остаётся открытой. Сборка без цифровой подписи издателя.

**Ограничения:** оценка — эвристика активности, а не обещание вирусности или точного определения сюжета; медиа и распознавание могут требовать ручной проверки. Обрабатывайте только свои файлы, свободно лицензированные материалы или записи, на которые получено разрешение. Импорт не обходит ограничения доступа. При ошибках HTTPS или недоступности ссылки используйте локальную копию, полученную законным способом. Публикация в соцсети и оплата рекламы выполняются отдельно; программа экспортирует файлы, не публикует их автоматически.

---

<a id="en"></a>
## 🇬🇧 English

**ISKRA** is a local desktop video studio for creating short-form clips from stream recordings, movies, TV episodes, and other long-form media. It helps identify noteworthy segments, edit videos, style subtitles, and export MP4 files for YouTube Shorts, TikTok, Reels, and other platforms. Local-file processing does not require cloud services or API keys.

### Two independent workspaces

| Capability | Streams | Movies & TV |
|---|---|---|
| Input | Local files; supports links to individual completed public YouTube, Twitch, and Kick recordings | Local movie and episode files |
| Detection | Audio activity and visual changes | Dialogue, action, or mixed scenes; pauses and shot changes |
| Layout | 5 options: full screen, webcam above, webcam below, circular webcam, full frame on a blurred background | 4 options: full frame on a background, vertical crop, square, wide frame |
| Aspect ratio | 9:16 | 9:16, 1:1, 16:9 |
| Audio and text | Local speech recognition, editing, SRT import | Select audio tracks, embedded text subtitles, external SRT, or Whisper |
| Organization | Dedicated stream projects | Dedicated movie/episode projects with season/episode labels |

### Interface previews

**Streams:** recording input, clip length and count, activity threshold, framing, and export settings.

![Streams workspace](docs/images/01-streams.png)

**Movies & TV:** dedicated scene-detection workspace with track selection, aspect ratios, and episode settings.

![Movies and TV workspace](docs/images/02-cinema.png)

**Editor:** ranked clips, playback preview, precise trimming, framing, subtitle, audio and banner controls, and an activity timeline.

![Movie clip editor](docs/images/03-editor.png)

![Stream clip editor with circular webcam](docs/images/05-stream-editor.png)

**Banners:** a demo banner in the preview with size and timing settings.

![Advertising banner editor](docs/images/06-banner.png)

**Export:** individual clips, multiple variations, and finished MP4/SRT files.

![Export screen](docs/images/04-export.png)

*These screenshots show the actual v1.1 interface running in a Linux/Chromium test environment. Demo footage is created from the application's original illustrations, not third-party movies. The Windows host is not shown. The UI currently uses Russian labels.*

### Features

#### 1. Import and highlight detection
- Import MP4, MOV, MKV, WebM, AVI, TS, FLV, and other supported FFmpeg formats.
- Open files through the native picker without compulsory copying; dragging a file in creates a local project copy.
- Link import for accessible, completed YouTube, Twitch, and Kick recordings in Streams mode, subject to connectivity, availability, and platform rules. Private recordings and live broadcasts are not supported.
- Activity score from 0–100 based on audio and visual changes. Adjustable minimum score, maximum number of clips (up to 20 per scan), approximate duration, and time range.
- Non-overlapping candidate segments, activity timeline, manual clip creation and removal, precise trimming, and a single-segment mode up to 180 seconds.

#### 2. Movies and TV episodes
- Dedicated scene-detection logic: dialogue, action, and mixed scenes. Uses pauses, dialogue density where text exists, motion, and approximate shot boundaries.
- Exclude a specified number of seconds at the beginning and end for intros/credits; analyze a selected interval.
- Multi-track audio selection, preferring Russian where language metadata is available.
- Embedded text subtitles, external SRT, or forced Whisper transcription. Image-based PGS/VobSub subtitles are unsupported.
- Automatically extract season and episode numbers from names such as `Title.S02E04.mkv`, override manually, and include `S02E04` in export names.
- Snap trim points to the nearest detected cut; export vertical, square, or widescreen clips.

#### 3. Editing, subtitles, and audio
- Vertical preview, timeline seeking, precise clip boundaries, and ±1 second adjustments.
- Manually select an embedded stream webcam region, adjust camera size and position, and reframe the main content without stretching.
- Multilingual offline CPU transcription using Whisper Small (whisper.cpp), Russian by default, English and additional languages, and automatic language detection.
- Word-level editing and timestamps, active-word highlighting, subtitle color and placement, suggested titles from transcript text, editable or optional titles.
- Import clip-relative SRT; in Movies & TV, import full-recording SRT or embedded text tracks. Export SRT alongside finished clips. Word timing derived from SRT is approximate.
- Profanity handling with a custom dictionary and manual word selection: keep, mute, beep, or hide in captions only. Check the rendered audio: preview plays the original, and muting affects the entire audio track during the selected interval.

#### 4. Advertising banners and variations
- Add your own PNG/JPEG/WebP graphics with their aspect ratio and transparency preserved when available.
- Drag banners within the preview; adjust size, appearance time, and duration.
- Create up to 10 variations of a segment by changing layout, start point, subtitles, title, banner placement, tempo, and color grading. The first version uses the current settings.
- Render a selected clip or a batch. ISKRA does not connect to ad networks or guarantee monetization.

#### 5. Export and performance
- MP4: H.264, yuv420p, AAC when audio is present. 30/60 FPS.
- 9:16: 540×960, 720×1280, 1080×1920; 1:1: 540/720/1080 px; 16:9: 960×540, 1280×720, 1920×1080 (additional ratios in Movies & TV mode).
- Hardware H.264 encoding via NVIDIA NVENC, Intel Quick Sync, or AMD AMF when supported; automatic CPU fallback on encoder failure.
- Fast and more precise analysis modes, quality/speed settings, single-pass audio/motion analysis, cached analysis and transcription, on-demand preview segments for long recordings.
- Job queue, progress, cancellation, viewing and downloading MP4/SRT, ZIP export bundles, and opening the output folder.
- Automatic project saving and Windows notification-area operation. Deleting a project does not delete original files stored outside its directory.

### Installation and quick start

**Requirements:** Windows 10/11 x64, Microsoft Edge WebView2 Runtime, free storage for the app, source files, caches, and rendered clips. Offline speech recognition requires AVX2, F16C, and FMA CPU instructions. A compatible GPU is optional. The full bundle is approximately 331 MB.

1. Download `Iskra-1.1-Windows-x64.zip` from Releases after the release is published.
2. Extract the entire `Iskra` folder to a writable location. Keep `core` and `WebView2Loader.dll` beside the executable.
3. Run `Искра.exe`. Install Microsoft Edge WebView2 Runtime from Microsoft if prompted.
4. Choose your workspace and an owned or authorized recording. Configure detection and press the highlighted Find button.
5. Review results, adjust framing, text, and audio, then render one MP4 or render all.
6. Find the output using Export → Open folder.

The full bundle includes Python, FFmpeg, Deno, and the speech model. To upgrade v1.0, fully exit the app, copy the contents of the `Iskra` directory in `Iskra-1.1-Update.zip` over the existing installation, and confirm file replacement. Keep your `Projects` directory and original media. Existing v1.0 projects appear in Streams.

### Technology and release validation

- Python 3.12, local HTTP interface bound to `127.0.0.1`, HTML/CSS/JavaScript, C++ Win32 + WebView2.
- FFmpeg/FFprobe, whisper.cpp, Whisper Small, yt-dlp, Deno. Third-party licenses and component information are in `core/licenses/`.
- 21 automated tests passed in the Linux release test; both workspaces were tested in Chromium. The median uncached audio/motion analysis time on a one-minute H.264 720p/30 FPS test recording was 1.30 seconds versus 1.84 seconds in v1.0 (~29% faster). This excludes transcription and rendering and is not an end-to-end speed claim.
- The Windows host was cross-compiled. Full v1.1 validation on Windows, actual GPU encoding, and live platform ingestion remain unverified. The build is not digitally signed by a publisher.

**Limitations:** heuristic scores do not guarantee virality or plot significance; review detected clips and recognition manually. Process only owned, freely licensed, or otherwise authorized media. Link import does not bypass access restrictions; if HTTPS or link import fails, choose an authorized local copy. Posting videos to social platforms and advertising payouts are separate: ISKRA exports media rather than automatically publishing it.
❤️ Поддержать автора / Support the developer

Если вам нравится ИСКРА и вы хотите поддержать развитие проекта, буду благодарен за любую добровольную помощь. Ваша поддержка помогает улучшать приложение, добавлять новые возможности и выпускать обновления.

If you enjoy ISKRA, consider supporting its development. Every donation helps improve the application and bring new features to life.

💎 USDT (TRON / TRC-20)
TAcPXHLMLKkMsKCAESzXZWsdWzUwhRaAwB

₿ Bitcoin (BTC)
bc1qhzgwpgh9k3zr8yzmwdqaqn7xaujh7wqnl86pfx

Спасибо за поддержку! / Thank you for your support! ❤️
