# Rin companion (`rin-companion`) — Детальний посібник / Detailed Guide / Ausführliches Handbuch

[← Портфоліо / Portfolio](../PORTFOLIO.md) · [Загальний посібник / Main guide / Haupthandbuch](../DETAILED_GUIDE.md)

*Локальний документ, не опублікований. Статус проєкту: **приватний, не публікується**. Написано 3 грудня 2026 року з реальних файлів робочої папки мосту (далі `<RinBridge>`). Word-копія: [`DETAILED_GUIDE.docx`](DETAILED_GUIDE.docx).*

Мови в цьому файлі: [Українська](#1-українська) · [English](#2-english) · [Deutsch](#3-deutsch) · [Примітки щодо перевірки / Verification notes / Prüfhinweise](#4-примітки-щодо-перевірки--verification-notes--prüfhinweise)

---

## 1. Українська

### 1.1 Що це і навіщо

Rin companion — це приватний локальний «мозок» для NPC-компаньйонки **Рін** у Project Zomboid (Build 42). Сам NPC (ходьба, бій, лікування, анімації) — це сторонній мод **Stay With Me** (Steam Workshop 3800989007). Мій проєкт — окрема програма на Python **RinBridge**, яка:

- читає, що гравець пише в чат мода (або каже голосом), і відповідає від імені Рін через локальну мовну модель **Gemma 4 E4B (heretic, GGUF Q4_K_M)** в **Ollama** (`igorls/gemma-4-E4B-it-heretic-GGUF:Q4_K_M`, `http://127.0.0.1:11434`);
- спілкується з грою **лише через файли**, які мод і так підтримує (`Zomboid\Lua\bridge\chat.txt`, `in.txt`, `out.txt`, `events.txt`): міст не робить ін'єкцій, не читає пам'ять гри і не змінює файли гри чи мода;
- розпізнає накази за змістом (українська, суржик, російська) і пише в гру лише команди з білого списку;
- озвучує Рін голосом Silero синхронно з хмаринками над головою; голосовий ввід — push-to-talk на бічній кнопці миші (faster-whisper на CPU).

Рін — «справжня» людина зі своєю історією: липень 1993, округ Нокс, Кентуккі; 25 років, з Луїсвілля, офіціантка в закусочній у Малдро, вечірні курси медсестер. Вона **не знає, що це гра**: розмови про гру, ШІ чи моди сприймає як дурний жарт або марення (промпт v4). Рін відповідає російською, гравець може говорити українською чи суржиком.

Тестова машина (з нотаток власника): RTX 4070 Super 12 GB. Роль: автор (особистий проєкт). Мета — навчитися будувати локальний LLM-конвеєр із суворими правилами безпеки, тестами якості і низькою затримкою.

### 1.2 Покрокова історія створення

Git-історії немає. Кроки **відновлено з коду**, дат файлів, `PLANS_UA.txt`, `README_UA.txt` і збережених звітів тестів. Більшість основних файлів датовано 8–11 жовтня 2026 року; `rin_bridge.py` і лаунчер оновлено 2 грудня 2026.

1. **Перший виклик моделі.** `rin_chat_test.py` з першим промптом `rin_system_prompt.txt`: один запит до Ollama `/api/chat` на рівень стосунків. У `rin_chat_test_results.json` — 8 відповідей, наприклад 0,61 с і ~114 токенів/с.
2. **Промпти v3 → v4.** `rin_system_prompt_v3_noexamples.txt` (31 рядок), потім `rin_system_prompt_v4.txt` (46 рядків): світ (Knox Event, 1993), біографія Рін, «хто є хто» (не плутати його рани з її), стиль мовлення, ставлення за рівнем дружби (Cold/Known/Pal/Friend/Close) і окрема романтична доріжка (none/Crush/Love). У шаблоні — змінні `{LEVEL}`, `{TRUST_VALUE}`, `{ROMANCE}`, `{SITUATION}`, `{LENGTH}`. Промпт дозволяє дорослі теми в межах ролі; правила романтики залежать від рівня. A/B-порівняння — `rin_ab_test.py`.
3. **Рушій відповідей `rin_core.py` (`RinBrain`).** Промпт + останні 7 обмінів (`HISTORY_TURNS`) + репліка гравця → Ollama (`num_ctx` 4096, `num_predict` 80, `temperature` 0.75, `keep_alive` 30m) → очищення (`clean`) → перевірки `analyze()`: повтори і майже-дублікати (3-грами, `SequenceMatcher`), шаблонні початки/кінцівки, правила романтики за рівнем, рід (жіночі форми про себе), плутанина ролей, англійська/українська, мета-слова. Якщо серйозність порушення ≥ 4 (`REGEN_MIN_SEVERITY`) — **перегенерація** (до 2 разів, `MAX_REGEN`) з підказкою, новим seed і +0,1 до температури; потім береться найкраща спроба, а за потреби — готова фраза `FALLBACK`. A/B у `rin_core_test.py` (31 відповідь): повтори початків 3 → 1, шаблонні фрази 4 → 1, порушення правил 1 → 0, відповідей з питанням 22 → 11; середня затримка 0,35 → 0,54 с (перша спроба в середньому 0,45 с). Тестувалася і 12B-модель (окремі JSON-звіти), але за замовчуванням лишилася E4B.
4. **Міст `rin_bridge.py`.** Мод дописує кожен рядок чату в `chat.txt` як `<seq> <hex(ім'я)> <hex(текст)>`; міст читає нові рядки (опитування 0,3 с, злиття реплік за 0,8 с), ігнорує системні імена (Server, admin…), викликає `RinBrain` і пише в `in.txt` рядок `<N> say hex:<utf8>`. Відповідь ріжеться на шматки до 100 символів (`CHUNK_MAX`, ліміт рядка 300). З `out.txt` (оновлюється ~кожні 0,5 с) міст бере дружбу/романтику, дні разом, рани, зомбі поруч, режим — і передає це в промпт як «ситуацію». Є режим `--dry-run` з файлами замість гри.
5. **Накази `rin_orders.py`.** Окремий короткий виклик тієї ж моделі (температура 0, logprobs як упевненість) повертає мітку (`protect`, `follow+protect`, `none` …) з урахуванням контексту (остання репліка Рін, стан гри). Поріг `MIN_CONF = 0.75`: нижче — це звичайна розмова. Кожна мітка мапиться на команди зі словника `ORDERS`; міст додатково перевіряє `ALLOWED_ORDER_LINES` і список заборонених `FORBIDDEN` (`menu`, `lose`, `despawn`, `goodbye`, `come`, `call`, `name`, `goto` …). Регулярні вирази відсікають «чужі слова», «що якби» і загальні питання. Звіт `orders_test_report.json`: 200/200 правильних, 0 хибних команд, медіана 134 мс.
6. **Голосовий ввід `rin_voice.py`.** `rin_stt_install.py` ставить `faster-whisper==1.2.1`, `ctranslate2`, `pynput` і моделі Whisper (CTranslate2) `small` (основна) і `large-v3-turbo` (запасна). Утримання бічної кнопки X1 → запис з 0,3 с «попереднього буфера», мінімум 0,3 с, максимум 20 с → розпізнавання на CPU (int8, 4 потоки), мова за замовчуванням `uk`. `rin_voice_test.py`: `small` у середньому 1,71 с, `turbo` 6,5 с на фразу.
7. **Голос Рін `rin_tts.py`.** `rin_tts_install.py` завантажує Silero `v5_5_ru` і окремо XTTS v2 у `tts_venv`. `rin_tts_voices.py` генерує власні голоси (вбудовування мовця у вільний слот). Обрано `rin_rand_08_fast10`, гучність 0.85. Клас `Speaker` синтезує на одному потоці зі зниженим пріоритетом (2 потоки torch); міст **запускає звук одночасно з хмаринкою** і чекає, поки Рін договорить, перед наступним шматком. Натискання кнопки розмови викликає `Speaker.interrupt()` — звук обривається за ~20 мс, текст іде далі.
8. **Небезпека `rin_danger.py`.** З полів `out.txt` (зомбі в радіусі 15 клітин, найближчий ворог, бій) рахується рівень 0–3; від нього залежать гучність голосу (100/60/42/35 %, бій 70 %) і довжина реплік, рідкісні фрази страху, реакції на крик/шепіт (клавіша Q) і «балачки від себе» в спокої. Пороги — на початку файлу.
9. **«Розум Рін» `rin_mind.py` + промпт v5.** Стан, яким володіє **код**, а не модель: параметри стосунків 0–100, настрої з часом згасання, спогади з пошуком (3–8 на відповідь), переконання, обіцянки, вибачення, м'які відмови. Модель додає прихований рядок `#TAGS e=… | i=… | ev=…`, який міст вирізає. Це додало ~0,25 с: `bench_latency.py` — медіана 0,345 с (шлях v4) проти 0,595 с (шлях v5 з розумом). Тест `rin_mind_test.py`: звіт 63/0.
10. **Запуск одним кліком.** `play_with_rin.bat` → `prepare_game.ps1` (звільняє ігрові порти, прибирає завислі екземпляри сервера, оновлює дозволи Java-модів) → `play_with_rin.ps1`: перевіряє/запускає Ollama, **завантажує модель у відеопам'ять до старту гри**, створює порожній `in.txt` (нічого не стирає), відкриває вікна «Rin bridge» і «Rin log» (`watch_log.ps1`), запускає гру через Steam. `reset_story.py` («Почати історію заново») скидає `rin_memory.json` з резервною копією.
11. **Приватна локальна копія мода.** Частина наказів (сортування по зонах, рубка дерев, робота з трупами/городом/тваринами, `stow`, `guard`, `generator`, `bring`, `love …`) працює лише з окремою **приватною копією** мода `BridgeRinLocal` (версія `0.6.8-rinlocal`), яка вмикається замість оригіналу. Оригінальний мод із Workshop не змінювався; копія призначена лише для особистого використання, як дозволяє ліцензія автора, і не входить у цей опис.

### 1.3 Як взаємодіють частини

```mermaid
flowchart LR
    Player["Гравець: чат мода / голос (PTT, кнопка X1)"] --> Chat["Zomboid/Lua/bridge/chat.txt"]
    Player -.->|"голос"| STT["rin_voice.py (faster-whisper, CPU)"]
    Chat --> Bridge["rin_bridge.py (Bridge.run / handle)"]
    STT --> Bridge
    Out["bridge/out.txt (стосунки, рани, зомбі, режим)"] --> Bridge
    Events["bridge/events.txt (завершені роботи)"] --> Bridge
    Bridge --> Orders["rin_orders.py classify (conf >= 0.75, білий список)"]
    Bridge --> Core["rin_core.py RinBrain (промпт v4 / v5, перевірки, перегенерація)"]
    Bridge --> Mind["rin_mind.py (стосунки, настрій, спогади, обіцянки)"]
    Bridge --> Danger["rin_danger.py (рівень небезпеки 0-3)"]
    Orders --> Ollama["Ollama: Gemma 4 E4B heretic (GPU)"]
    Core --> Ollama
    Bridge --> In["bridge/in.txt: N say hex:... / накази з білого списку"]
    Bridge --> TTS["rin_tts.py Speaker (Silero v5_5_ru, CPU)"]
    In --> Mod["Мод Stay With Me (сторонній, не входить)"]
    Mod --> Out
```

**Файловий протокол (з коментарів у коді мосту):** мод опитує `in.txt` ~6 разів на секунду; рядок `<N> <cmd> <args>` виконується один раз, якщо `N` більший за останнє підтвердження; мод не обрізає файл і пропускає старі рядки при завантаженні. Мод вмикає файловий міст, лише якщо `in.txt` існував під час завантаження збереження. Результат команди з'являється в `out.txt` (`ack`/`result`), і міст пише в лог «Мод виконав команду N».

**Порядок обробки однієї репліки:** нові рядки `chat.txt` (або текст з мікрофона) → перевірка на крик/шепіт → `rin_orders.classify` → якщо наказ і упевненість ≥ 0,75 → запис команд у `in.txt` і очікування результату мода (для heal/wash до 2 с) → `RinBrain.respond` з ситуацією з `out.txt`, станом наказів і контекстом `rin_mind` → поділ на шматки → для кожного: `say` у `in.txt` + звук Silero одночасно → пауза до кінця фрази → збереження пам'яті (`rin_memory.json`, `rin_mind.json`).

**Розмір коду (перераховано 3.12.2026):**

| Група | Файли | Рядків |
|---|---|---|
| Основні модулі (`rin_bridge` 1591, `rin_mind` 1057, `rin_orders` 941, `rin_core` 606, `rin_danger` 431, `rin_tts` 391, `rin_voice` 345, `rin_tts_voices` 180, `reset_story` 89) | 9 | 5631 |
| Тестові й бенчмарк-скрипти | 10 | 1627 |
| Лаунчери (`.bat`/`.ps1`) | 9 | 466 |
| Інсталятори (`rin_stt_install`, `rin_tts_install`, `rin_pull`) | 3 | 178 |
| Промпти (`rin_system_prompt*.txt`, v1/v3/v4/v5) | 4 | 193 |
| Усі `.py` у корені папки (включно з ~58 разовими діагностичними скриптами) | 80 | 10 865 |

### 1.4 Встановлення, запуск, тести

Потрібно: Windows, Python 3.11, Ollama з моделлю `igorls/gemma-4-E4B-it-heretic-GGUF:Q4_K_M`, Project Zomboid (B42) з увімкненим модом Stay With Me, мікрофон і колонки для голосу. Голосові залежності ставлять `rin_stt_install.py` і `rin_tts_install.py` (окремого `requirements.txt` немає).

```text
play_with_rin.bat                 рекомендований запуск: Ollama -> модель у VRAM -> міст -> гра
play_with_rin.bat -DryRun         пробний прохід лаунчера без запуску
play_with_rin.bat -NoRinVoice     без голосу Рін
start_rin_bridge.bat              лише міст (голос + PTT), гру запускаєте самі
start_rin_bridge_text.bat         лише текст: без мікрофона і голосу
python rin_bridge.py --dry-run <chat.txt> --dry-out <out.txt>   без гри, на файлах
python rin_bridge.py --orders off | --mind off | --tts off | --stt-model turbo | --ptt x2
reset_story.bat                   «Почати історію заново» (з резервною копією пам'яті)
```

Тести — це **скрипти, а не unittest**; більшість потребує запущеної Ollama з моделлю (а голосові — мікрофона й звуку):

```text
python rin_orders_test.py         класифікація наказів -> orders_test_report.json
python rin_mind_test.py           розум Рін (live); --offline = лише офлайн-перевірки
python rin_core_test.py           A/B старий промпт v3 проти rin_core v4
python bench_latency.py old|new   затримка: шлях v4 проти шляху з rin_mind
python replay_test.py <мітка>     реальні складні репліки через сухий міст
start_rin_voice_test.bat          інтерактивний тест розпізнавання (small/turbo)
start_rin_tts_test.bat            прослуховування голосів Silero/XTTS
```

**Що перевірено для цього посібника.** На копії коду в Linux (Python 3.13) `python rin_mind_test.py --offline` дав **46/46 OK**. Живі тести не запускалися: міст і Ollama на ПК власника не чіпали. Останні збережені звіти (8 жовтня 2026): накази 200/200, хибних команд 0 (медіана 134 мс); `rin_mind_test` 63/0; розпізнавання `small` 1,71 с / `turbo` 6,5 с на фразу; бенчмарк затримки — медіана 0,345 с (v4) і 0,595 с (v5 з розумом). Типова перша відповідь за нотатками власника — ~0,25–0,45 с на коротких репліках.

### 1.5 Глосарій

- **NPC-компаньйон** — персонаж під керуванням гри, що супроводжує гравця.
- **Stay With Me** — сторонній мод Project Zomboid, що дає NPC-компаньйона і файловий міст; у проєкт не входить.
- **Файловий міст (file bridge)** — обмін текстовими файлами `chat.txt`/`in.txt`/`out.txt`/`events.txt` замість втручання в процес гри.
- **Ollama** — локальний сервер для запуску мовних моделей; API на `127.0.0.1:11434`.
- **Gemma 4 E4B heretic, GGUF Q4_K_M** — компактна мовна модель (варіант без цензурних відмов), стиснена до 4 біт для відеокарти.
- **Системний промпт v4/v5** — інструкція з характером Рін; v5 = v4 + внутрішнє життя і прихований рядок тегів.
- **Перегенерація (reroll)** — повторний запит з новим seed, якщо відповідь порушує правила або повторюється.
- **Seed / temperature** — початкове значення випадковості / міра «творчості» відповіді.
- **Logprobs, упевненість (confidence)** — ймовірності токенів; тут — оцінка, наскільки модель певна мітки наказу.
- **Білий список (whitelist)** — повний перелік дозволених команд; усе інше заборонено.
- **STT (speech-to-text), faster-whisper** — перетворення мови на текст; реалізація Whisper на CTranslate2.
- **PTT (push-to-talk)** — запис лише поки утримується кнопка.
- **TTS (text-to-speech), Silero, XTTS v2** — синтез мови; Silero швидкий на CPU, XTTS v2 — клонування голосу (повільний на CPU).
- **Хмаринка (speech bubble)** — текст над головою персонажа в грі.
- **Dry-run** — сухий прогін на файлах без гри.
- **VRAM** — пам'ять відеокарти; модель завантажується туди до старту гри.

### 1.6 Обмеження і що не зроблено

- **Оригінальний мод «Stay With Me» — сторонній і НЕ входить у проєкт та не поширюється.** Ліцензія мода забороняє перевикладати код чи змінені копії, але дозволяє змінювати його для власного використання. Тому Rin companion — **приватний локальний міст, не призначений для публічної публікації**; цей опис і код на GitHub не викладаються.
- Без мода міст не працює: усі дії Рін виконує мод. Розширені накази потребують приватної локальної копії мода (див. 1.2, крок 11), яка теж не поширюється.
- Рін відповідає лише російською (так задано в промпті); розпізнавання налаштоване на українську/суржик.
- Модель інколи забуває рядок тегів v5 (тоді відповідь береться як є); розум додає ~0,25 с затримки.
- Деякі сигнали непрямі: «гравець крадеться» визначається за анімацією; точна кількість зомбі далі 15 клітин і напрямок натовпу недоступні без змін у моді (`PLANS_UA.txt`).
- Лаунчери містять абсолютні шляхи машини автора (наприклад, шлях до Python 3.11); на іншому ПК їх треба правити.
- Тести залежать від живої Ollama і не оформлені як unittest; у корені папки багато разових діагностичних скриптів і логів.
- **Заплановано, ще не зроблено:** XTTS-голос у живій грі (XTTS v2 встановлено й протестовано окремо, але міст використовує Silero; план — тест на GPU, не заважаючи E4B); ефект шепоту (код `rin_danger.shape` є, вимкнений); позиційний голос; стосунки від похвали голосом через мод. Голосовий ввід Whisper уже **реалізовано** (faster-whisper, CPU); подальші покращення розпізнавання — у планах.

---

## 2. English

### 2.1 What it is and why it was made

Rin companion is a private, local "brain" for **Rin**, an NPC companion in Project Zomboid (Build 42). The NPC itself (walking, fighting, healing, animations) comes from the third-party mod **Stay With Me** (Steam Workshop 3800989007). My project is a separate Python program, **RinBridge**, which:

- reads what the player types in the mod's chat (or says by voice) and answers as Rin through a local language model, **Gemma 4 E4B (heretic, GGUF Q4_K_M)** in **Ollama** (`igorls/gemma-4-E4B-it-heretic-GGUF:Q4_K_M`, `http://127.0.0.1:11434`);
- talks to the game **only through files** the mod already supports (`Zomboid\Lua\bridge\chat.txt`, `in.txt`, `out.txt`, `events.txt`): no injection, no reading game memory, and no changes to game or mod files;
- understands orders by meaning (Ukrainian, surzhyk, Russian) and writes only whitelisted commands to the game;
- voices Rin with Silero, in sync with her speech bubbles; voice input is push-to-talk on a mouse side button (faster-whisper on CPU).

Rin is written as a "real" person with a backstory: July 1993, Knox County, Kentucky; 25, from Louisville, a diner waitress in Muldraugh taking evening nursing classes. She **does not know she is in a game**: talk about games, AI or mods is a dumb joke or fever talk to her (prompt v4). Rin answers in Russian; the player may speak Ukrainian or surzhyk.

Test machine (owner's notes): RTX 4070 Super 12 GB. Role: author (personal project). The goal was to learn how to build a local LLM pipeline with strict safety rules, quality tests and low latency.

### 2.2 Step-by-step creation story

There is no git history. Steps are **reconstructed from the code**, file dates, `PLANS_UA.txt`, `README_UA.txt` and saved test reports. Most core files date from 8–11 October 2026; `rin_bridge.py` and the launcher were updated on 2 December 2026.

1. **First model call.** `rin_chat_test.py` with the first prompt `rin_system_prompt.txt`: one Ollama `/api/chat` request per relationship level. `rin_chat_test_results.json` holds 8 replies, e.g. 0.61 s at ~114 tokens/s.
2. **Prompts v3 → v4.** `rin_system_prompt_v3_noexamples.txt` (31 lines), then `rin_system_prompt_v4.txt` (46 lines): the world (Knox Event, 1993), Rin's backstory, "who is who" (never take his wounds as hers), speaking style, attitude by friendship level (Cold/Known/Pal/Friend/Close) and a separate romance track (none/Crush/Love). Template variables: `{LEVEL}`, `{TRUST_VALUE}`, `{ROMANCE}`, `{SITUATION}`, `{LENGTH}`. The prompt allows mature themes in character; romance rules depend on the level. A/B comparison: `rin_ab_test.py`.
3. **Reply engine `rin_core.py` (`RinBrain`).** Prompt + last 7 exchanges (`HISTORY_TURNS`) + player line → Ollama (`num_ctx` 4096, `num_predict` 80, `temperature` 0.75, `keep_alive` 30m) → clean-up → `analyze()` checks: repetition and near-duplicates (3-grams, `SequenceMatcher`), stock openers/endings, romance rules by level, grammatical gender, role mix-ups, English/Ukrainian, meta words. If a violation has severity ≥ 4 (`REGEN_MIN_SEVERITY`), it **rerolls** (up to 2 times, `MAX_REGEN`) with a hint, a new seed and +0.1 temperature, then takes the best attempt or, if needed, a canned `FALLBACK` line. A/B in `rin_core_test.py` (31 replies): repeated openers 3 → 1, stock phrases 4 → 1, rule violations 1 → 0, replies with a question 22 → 11; average latency 0.35 → 0.54 s (first attempt 0.45 s on average). A 12B model was also tested (separate JSON reports), but E4B stayed the default.
4. **Bridge `rin_bridge.py`.** The mod appends every chat line to `chat.txt` as `<seq> <hex(name)> <hex(text)>`; the bridge reads new lines (0.3 s polling, lines within 0.8 s merged), ignores system names (Server, admin…), calls `RinBrain` and writes `<N> say hex:<utf8>` to `in.txt`. Replies are split into chunks of up to 100 characters (`CHUNK_MAX`, 300-character line limit). From `out.txt` (refreshed ~every 0.5 s) it takes friendship/romance, days together, wounds, nearby zombies and mode, and passes them to the prompt as the "situation". A `--dry-run` mode uses files instead of the game.
5. **Orders `rin_orders.py`.** A separate short call to the same model (temperature 0, logprobs as confidence) returns a label (`protect`, `follow+protect`, `none` …), taking context into account (Rin's last line, game state). Threshold `MIN_CONF = 0.75`: below it the line is normal talk. Each label maps to commands in `ORDERS`; the bridge also checks `ALLOWED_ORDER_LINES` and a `FORBIDDEN` list (`menu`, `lose`, `despawn`, `goodbye`, `come`, `call`, `name`, `goto` …). Regexes filter reported speech, "what if" and general questions. `orders_test_report.json`: 200/200 correct, 0 false commands, median 134 ms.
6. **Voice input `rin_voice.py`.** `rin_stt_install.py` installs `faster-whisper==1.2.1`, `ctranslate2`, `pynput` and the Whisper (CTranslate2) models `small` (main) and `large-v3-turbo` (fallback). Holding side button X1 records with a 0.3 s pre-roll, minimum 0.3 s, maximum 20 s → recognition on CPU (int8, 4 threads), default language `uk`. `rin_voice_test.py`: `small` 1.71 s, `turbo` 6.5 s per phrase on average.
7. **Rin's voice `rin_tts.py`.** `rin_tts_install.py` downloads Silero `v5_5_ru` and, separately, XTTS v2 into `tts_venv`. `rin_tts_voices.py` generates custom voices (a speaker embedding in an unused slot). The chosen voice is `rin_rand_08_fast10`, volume 0.85. The `Speaker` class synthesizes on one below-normal-priority thread (2 torch threads); the bridge **starts the audio together with the bubble** and waits until she finishes before the next chunk. Pressing the talk button calls `Speaker.interrupt()`: audio stops within ~20 ms while the text continues.
8. **Danger `rin_danger.py`.** From `out.txt` fields (zombies within 15 tiles, nearest hostile, fight) it computes a level 0–3 that sets voice volume (100/60/42/35 %, close combat 70 %) and reply length, plus rare fear lines, reactions to shouts/whispers (Q key) and idle chatter when calm. Thresholds are at the top of the file.
9. **"Rin's mind" `rin_mind.py` + prompt v5.** State owned by **code**, not by the model: relationship parameters 0–100, moods that decay over time, memories with retrieval (3–8 per reply), beliefs, promises, apologies, mild refusals. The model adds a hidden `#TAGS e=… | i=… | ev=…` line that the bridge strips. This costs ~0.25 s: `bench_latency.py` median 0.345 s (v4 path) vs 0.595 s (v5 path with the mind). `rin_mind_test.py` report: 63/0.
10. **One-click start.** `play_with_rin.bat` → `prepare_game.ps1` (frees game ports, removes hung server instances, refreshes Java-mod approvals) → `play_with_rin.ps1`: checks/starts Ollama, **loads the model into VRAM before the game starts**, creates an empty `in.txt` (deletes nothing), opens the "Rin bridge" and "Rin log" windows (`watch_log.ps1`) and starts the game via Steam. `reset_story.py` ("start the story over") resets `rin_memory.json` with a backup.
11. **Private local mod copy.** Some orders (zone sorting, tree chopping, corpse/garden/animal jobs, `stow`, `guard`, `generator`, `bring`, `love …`) work only with a separate **private copy** of the mod, `BridgeRinLocal` (version `0.6.8-rinlocal`), enabled instead of the original. The original Workshop mod was not changed; the copy is for personal use only, as the author's license allows, and is not part of this write-up.

### 2.3 How the parts interact

```mermaid
flowchart LR
    Player["Player: mod chat / voice (PTT, X1 button)"] --> Chat["Zomboid/Lua/bridge/chat.txt"]
    Player -.->|"voice"| STT["rin_voice.py (faster-whisper, CPU)"]
    Chat --> Bridge["rin_bridge.py (Bridge.run / handle)"]
    STT --> Bridge
    Out["bridge/out.txt (relationship, wounds, zombies, mode)"] --> Bridge
    Events["bridge/events.txt (finished jobs)"] --> Bridge
    Bridge --> Orders["rin_orders.py classify (conf >= 0.75, whitelist)"]
    Bridge --> Core["rin_core.py RinBrain (prompt v4 / v5, checks, reroll)"]
    Bridge --> Mind["rin_mind.py (relationship, mood, memories, promises)"]
    Bridge --> Danger["rin_danger.py (danger level 0-3)"]
    Orders --> Ollama["Ollama: Gemma 4 E4B heretic (GPU)"]
    Core --> Ollama
    Bridge --> In["bridge/in.txt: N say hex:... / whitelisted orders"]
    Bridge --> TTS["rin_tts.py Speaker (Silero v5_5_ru, CPU)"]
    In --> Mod["Stay With Me mod (third-party, not included)"]
    Mod --> Out
```

**File protocol (from the comments in the bridge code):** the mod polls `in.txt` ~6 times per second; a line `<N> <cmd> <args>` runs once if `N` is greater than the last acknowledged number; the mod never truncates the file and skips old lines on game load. The mod enables the file bridge only if `in.txt` existed when the save was loaded. Command results appear in `out.txt` (`ack`/`result`), and the bridge logs "the mod executed command N".

**Processing one line:** new `chat.txt` lines (or microphone text) → shout/whisper check → `rin_orders.classify` → if it is an order with confidence ≥ 0.75 → write commands to `in.txt` and wait for the mod's result (up to 2 s for heal/wash) → `RinBrain.respond` with the situation from `out.txt`, the order state and `rin_mind` context → split into chunks → for each chunk: `say` into `in.txt` and Silero audio at the same moment → pause until she finishes → save memory (`rin_memory.json`, `rin_mind.json`).

**Code size (recounted 3 Dec 2026):**

| Group | Files | Lines |
|---|---|---|
| Core modules (`rin_bridge` 1591, `rin_mind` 1057, `rin_orders` 941, `rin_core` 606, `rin_danger` 431, `rin_tts` 391, `rin_voice` 345, `rin_tts_voices` 180, `reset_story` 89) | 9 | 5631 |
| Test and benchmark scripts | 10 | 1627 |
| Launchers (`.bat`/`.ps1`) | 9 | 466 |
| Installers (`rin_stt_install`, `rin_tts_install`, `rin_pull`) | 3 | 178 |
| Prompts (`rin_system_prompt*.txt`, v1/v3/v4/v5) | 4 | 193 |
| All `.py` files in the folder root (including ~58 one-off diagnostic scripts) | 80 | 10,865 |

### 2.4 Install, run, test

Requirements: Windows, Python 3.11, Ollama with `igorls/gemma-4-E4B-it-heretic-GGUF:Q4_K_M`, Project Zomboid (B42) with the Stay With Me mod enabled, a microphone and speakers for voice. Voice dependencies are installed by `rin_stt_install.py` and `rin_tts_install.py` (there is no separate `requirements.txt`).

```text
play_with_rin.bat                 recommended: Ollama -> model into VRAM -> bridge -> game
play_with_rin.bat -DryRun         launcher test pass, starts nothing
play_with_rin.bat -NoRinVoice     without Rin's voice
start_rin_bridge.bat              bridge only (voice + PTT), start the game yourself
start_rin_bridge_text.bat         text only: no microphone, no voice
python rin_bridge.py --dry-run <chat.txt> --dry-out <out.txt>   no game, files only
python rin_bridge.py --orders off | --mind off | --tts off | --stt-model turbo | --ptt x2
reset_story.bat                   "start the story over" (memory is backed up)
```

The tests are **scripts, not unittest**; most need a running Ollama with the model (and the voice ones a microphone and audio):

```text
python rin_orders_test.py         order classification -> orders_test_report.json
python rin_mind_test.py           Rin's mind (live); --offline = offline checks only
python rin_core_test.py           A/B old v3 prompt vs rin_core v4
python bench_latency.py old|new   latency: v4 path vs rin_mind path
python replay_test.py <label>     real hard lines through the dry bridge
start_rin_voice_test.bat          interactive speech recognition test (small/turbo)
start_rin_tts_test.bat            listen to Silero/XTTS voices
```

**What was checked for this guide.** On a copy of the code on Linux (Python 3.13), `python rin_mind_test.py --offline` gave **46/46 OK**. Live tests were not run: the bridge and Ollama on the owner's PC were not touched. The latest saved reports (8 October 2026): orders 200/200, 0 false commands (median 134 ms); `rin_mind_test` 63/0; recognition `small` 1.71 s / `turbo` 6.5 s per phrase; latency bench median 0.345 s (v4) and 0.595 s (v5 with the mind). The owner's notes give ~0.25–0.45 s for a typical first reply to short lines.

### 2.5 Glossary

- **NPC companion** — a game-controlled character who travels with the player.
- **Stay With Me** — a third-party Project Zomboid mod that provides the NPC companion and the file bridge; not included in this project.
- **File bridge** — exchanging text files `chat.txt`/`in.txt`/`out.txt`/`events.txt` instead of touching the game process.
- **Ollama** — a local server for running language models; API at `127.0.0.1:11434`.
- **Gemma 4 E4B heretic, GGUF Q4_K_M** — a compact language model (a variant without canned refusals), quantized to 4 bits for the GPU.
- **System prompt v4/v5** — the instruction that defines Rin; v5 = v4 + inner life and a hidden tag line.
- **Reroll (regeneration)** — asking again with a new seed when a reply breaks rules or repeats itself.
- **Seed / temperature** — the starting value for randomness / how "creative" the reply is.
- **Logprobs, confidence** — token probabilities; here, how sure the model is about an order label.
- **Whitelist** — the complete list of allowed commands; everything else is forbidden.
- **STT (speech-to-text), faster-whisper** — turning speech into text; a CTranslate2 implementation of Whisper.
- **PTT (push-to-talk)** — recording only while a button is held.
- **TTS (text-to-speech), Silero, XTTS v2** — speech synthesis; Silero is fast on CPU, XTTS v2 clones voices (slow on CPU).
- **Speech bubble** — text shown above a character's head in the game.
- **Dry run** — a run on files, without the game.
- **VRAM** — GPU memory; the model is loaded there before the game starts.

### 2.6 Limitations and what was not done

- **The original "Stay With Me" mod is third-party and is NOT included or redistributed.** Its license forbids re-uploading its code or modified copies but allows changing it for personal use. Rin companion is therefore a **private local bridge, not intended for public publishing**; neither this write-up nor the code is put on GitHub.
- The bridge does nothing without the mod: the mod performs all of Rin's actions. The extended orders need the private local mod copy (see 2.2, step 11), which is not distributed either.
- Rin answers only in Russian (set in the prompt); speech recognition is tuned for Ukrainian/surzhyk.
- The model sometimes forgets the v5 tag line (the reply is then used as is); the mind adds ~0.25 s latency.
- Some signals are indirect: "player is sneaking" is inferred from an animation; exact zombie counts beyond 15 tiles and horde direction are unavailable without mod changes (`PLANS_UA.txt`).
- Launchers contain absolute paths from the author's machine (e.g. the Python 3.11 path); they must be edited on another PC.
- Tests depend on a live Ollama and are not unittest-based; the folder root holds many one-off diagnostic scripts and logs.
- **Planned, not done yet:** XTTS voice in the live game (XTTS v2 is installed and benchmarked separately, but the bridge uses Silero; the plan is a GPU test that does not get in the way of E4B); a whisper voice effect (code exists in `rin_danger.shape`, disabled); positional voice; relationship gains from spoken praise through the mod. Whisper voice input is **already implemented** (faster-whisper, CPU); further recognition improvements are planned.

---

## 3. Deutsch

### 3.1 Was es ist und warum es entstand

Rin companion ist ein privates, lokales „Gehirn“ für **Rin**, eine NPC-Begleiterin in Project Zomboid (Build 42). Der NPC selbst (Laufen, Kämpfen, Heilen, Animationen) stammt aus der Drittanbieter-Mod **Stay With Me** (Steam Workshop 3800989007). Mein Projekt ist ein separates Python-Programm, **RinBridge**, das:

- liest, was der Spieler in den Chat der Mod schreibt (oder per Stimme sagt), und als Rin über ein lokales Sprachmodell antwortet: **Gemma 4 E4B (heretic, GGUF Q4_K_M)** in **Ollama** (`igorls/gemma-4-E4B-it-heretic-GGUF:Q4_K_M`, `http://127.0.0.1:11434`);
- mit dem Spiel **nur über Dateien** kommuniziert, die die Mod ohnehin unterstützt (`Zomboid\Lua\bridge\chat.txt`, `in.txt`, `out.txt`, `events.txt`): keine Injection, kein Lesen des Spielspeichers, keine Änderungen an Spiel- oder Mod-Dateien;
- Befehle nach ihrer Bedeutung erkennt (Ukrainisch, Surschyk, Russisch) und nur Befehle aus einer Whitelist ins Spiel schreibt;
- Rin mit Silero vertont, synchron zu ihren Sprechblasen; Spracheingabe per Push-to-Talk auf einer Maus-Seitentaste (faster-whisper auf der CPU).

Rin ist als „echte“ Person mit Vorgeschichte angelegt: Juli 1993, Knox County, Kentucky; 25 Jahre, aus Louisville, Kellnerin in einem Diner in Muldraugh, Abendkurse in Krankenpflege. Sie **weiß nicht, dass sie in einem Spiel ist**: Gerede über Spiele, KI oder Mods hält sie für einen dummen Witz oder Fieberwahn (Prompt v4). Rin antwortet auf Russisch; der Spieler darf Ukrainisch oder Surschyk sprechen.

Testrechner (Notizen des Eigentümers): RTX 4070 Super 12 GB. Rolle: Autor (persönliches Projekt). Ziel war es, eine lokale LLM-Pipeline mit strengen Sicherheitsregeln, Qualitätstests und geringer Latenz zu bauen.

### 3.2 Schritt-für-Schritt-Entstehung

Es gibt keine git-Historie. Die Schritte sind **aus dem Code rekonstruiert**, aus Dateidaten, `PLANS_UA.txt`, `README_UA.txt` und gespeicherten Testberichten. Die meisten Kerndateien stammen vom 8.–11. Oktober 2026; `rin_bridge.py` und der Launcher wurden am 2. Dezember 2026 aktualisiert.

1. **Erster Modellaufruf.** `rin_chat_test.py` mit dem ersten Prompt `rin_system_prompt.txt`: eine Ollama-Anfrage `/api/chat` pro Beziehungsstufe. `rin_chat_test_results.json` enthält 8 Antworten, z. B. 0,61 s bei ~114 Token/s.
2. **Prompts v3 → v4.** `rin_system_prompt_v3_noexamples.txt` (31 Zeilen), dann `rin_system_prompt_v4.txt` (46 Zeilen): die Welt (Knox Event, 1993), Rins Vorgeschichte, „wer ist wer“ (seine Wunden nie als ihre nehmen), Sprechstil, Haltung nach Freundschaftsstufe (Cold/Known/Pal/Friend/Close) und eine separate Romantik-Spur (none/Crush/Love). Template-Variablen: `{LEVEL}`, `{TRUST_VALUE}`, `{ROMANCE}`, `{SITUATION}`, `{LENGTH}`. Der Prompt erlaubt Themen für Erwachsene innerhalb der Rolle; die Romantikregeln hängen von der Stufe ab. A/B-Vergleich: `rin_ab_test.py`.
3. **Antwort-Engine `rin_core.py` (`RinBrain`).** Prompt + letzte 7 Wechsel (`HISTORY_TURNS`) + Spielerzeile → Ollama (`num_ctx` 4096, `num_predict` 80, `temperature` 0.75, `keep_alive` 30m) → Bereinigung → Prüfungen in `analyze()`: Wiederholungen und Beinahe-Duplikate (3-Gramme, `SequenceMatcher`), Floskeln am Anfang/Ende, Romantikregeln nach Stufe, grammatisches Geschlecht, Rollenverwechslung, Englisch/Ukrainisch, Meta-Wörter. Ab Schweregrad 4 (`REGEN_MIN_SEVERITY`) wird **neu generiert** (bis zu 2-mal, `MAX_REGEN`) mit Hinweis, neuem Seed und +0,1 Temperatur; danach wird der beste Versuch genommen, notfalls eine vorgefertigte `FALLBACK`-Zeile. A/B in `rin_core_test.py` (31 Antworten): wiederholte Anfänge 3 → 1, Floskeln 4 → 1, Regelverstöße 1 → 0, Antworten mit Frage 22 → 11; mittlere Latenz 0,35 → 0,54 s (erster Versuch im Mittel 0,45 s). Ein 12B-Modell wurde ebenfalls getestet (eigene JSON-Berichte), Standard blieb aber E4B.
4. **Brücke `rin_bridge.py`.** Die Mod hängt jede Chatzeile an `chat.txt` an, als `<seq> <hex(Name)> <hex(Text)>`; die Brücke liest neue Zeilen (Abfrage alle 0,3 s, Zeilen innerhalb von 0,8 s werden zusammengeführt), ignoriert Systemnamen (Server, admin…), ruft `RinBrain` auf und schreibt `<N> say hex:<utf8>` in `in.txt`. Antworten werden in Stücke bis 100 Zeichen geteilt (`CHUNK_MAX`, Zeilenlimit 300). Aus `out.txt` (ca. alle 0,5 s aktualisiert) nimmt sie Freundschaft/Romantik, gemeinsame Tage, Wunden, Zombies in der Nähe und Modus und gibt sie als „Situation“ an den Prompt. Ein `--dry-run`-Modus nutzt Dateien statt des Spiels.
5. **Befehle `rin_orders.py`.** Ein separater kurzer Aufruf desselben Modells (Temperatur 0, Logprobs als Konfidenz) liefert ein Label (`protect`, `follow+protect`, `none` …) unter Berücksichtigung des Kontexts (Rins letzte Zeile, Spielzustand). Schwelle `MIN_CONF = 0.75`: darunter ist es normales Gespräch. Jedes Label wird über `ORDERS` auf Befehle abgebildet; die Brücke prüft zusätzlich `ALLOWED_ORDER_LINES` und eine `FORBIDDEN`-Liste (`menu`, `lose`, `despawn`, `goodbye`, `come`, `call`, `name`, `goto` …). Reguläre Ausdrücke filtern wiedergegebene Rede, „was wäre wenn“ und allgemeine Fragen. `orders_test_report.json`: 200/200 korrekt, 0 falsche Befehle, Median 134 ms.
6. **Spracheingabe `rin_voice.py`.** `rin_stt_install.py` installiert `faster-whisper==1.2.1`, `ctranslate2`, `pynput` sowie die Whisper-Modelle (CTranslate2) `small` (Haupt) und `large-v3-turbo` (Reserve). Halten der Seitentaste X1 nimmt mit 0,3 s Vorlauf auf, mindestens 0,3 s, höchstens 20 s → Erkennung auf der CPU (int8, 4 Threads), Standardsprache `uk`. `rin_voice_test.py`: `small` im Mittel 1,71 s, `turbo` 6,5 s pro Satz.
7. **Rins Stimme `rin_tts.py`.** `rin_tts_install.py` lädt Silero `v5_5_ru` und separat XTTS v2 in `tts_venv`. `rin_tts_voices.py` erzeugt eigene Stimmen (Sprecher-Embedding in einem freien Slot). Gewählt wurde `rin_rand_08_fast10`, Lautstärke 0.85. Die Klasse `Speaker` synthetisiert auf einem Thread mit niedriger Priorität (2 Torch-Threads); die Brücke **startet den Ton gleichzeitig mit der Sprechblase** und wartet, bis Rin fertig ist, bevor das nächste Stück kommt. Ein Druck auf die Sprechtaste ruft `Speaker.interrupt()` auf: der Ton stoppt in ~20 ms, der Text läuft weiter.
8. **Gefahr `rin_danger.py`.** Aus Feldern von `out.txt` (Zombies im Umkreis von 15 Feldern, nächster Feind, Kampf) wird eine Stufe 0–3 berechnet, die Lautstärke (100/60/42/35 %, Nahkampf 70 %) und Antwortlänge bestimmt, dazu seltene Angstsätze, Reaktionen auf Rufen/Flüstern (Taste Q) und eigenes Geplauder bei Ruhe. Die Schwellen stehen am Dateianfang.
9. **„Rins Verstand“ `rin_mind.py` + Prompt v5.** Zustand, den der **Code** verwaltet, nicht das Modell: Beziehungswerte 0–100, Stimmungen, die mit der Zeit abklingen, Erinnerungen mit Abruf (3–8 pro Antwort), Überzeugungen, Versprechen, Entschuldigungen, sanfte Ablehnungen. Das Modell fügt eine versteckte Zeile `#TAGS e=… | i=… | ev=…` hinzu, die die Brücke entfernt. Kosten ~0,25 s: `bench_latency.py` Median 0,345 s (v4-Pfad) gegenüber 0,595 s (v5-Pfad mit Verstand). Bericht `rin_mind_test.py`: 63/0.
10. **Start mit einem Klick.** `play_with_rin.bat` → `prepare_game.ps1` (gibt Spielports frei, entfernt hängende Serverinstanzen, aktualisiert Java-Mod-Freigaben) → `play_with_rin.ps1`: prüft/startet Ollama, **lädt das Modell vor dem Spielstart in den VRAM**, legt eine leere `in.txt` an (löscht nichts), öffnet die Fenster „Rin bridge“ und „Rin log“ (`watch_log.ps1`) und startet das Spiel über Steam. `reset_story.py` („Geschichte neu beginnen“) setzt `rin_memory.json` mit Sicherung zurück.
11. **Private lokale Mod-Kopie.** Einige Befehle (Sortieren nach Zonen, Bäume fällen, Leichen-/Garten-/Tierarbeiten, `stow`, `guard`, `generator`, `bring`, `love …`) funktionieren nur mit einer separaten **privaten Kopie** der Mod, `BridgeRinLocal` (Version `0.6.8-rinlocal`), die statt des Originals aktiviert wird. Die Original-Workshop-Mod wurde nicht verändert; die Kopie dient nur dem persönlichen Gebrauch, wie es die Lizenz des Autors erlaubt, und ist nicht Teil dieser Beschreibung.

### 3.3 Wie die Teile zusammenwirken

```mermaid
flowchart LR
    Player["Spieler: Mod-Chat / Stimme (PTT, Taste X1)"] --> Chat["Zomboid/Lua/bridge/chat.txt"]
    Player -.->|"Stimme"| STT["rin_voice.py (faster-whisper, CPU)"]
    Chat --> Bridge["rin_bridge.py (Bridge.run / handle)"]
    STT --> Bridge
    Out["bridge/out.txt (Beziehung, Wunden, Zombies, Modus)"] --> Bridge
    Events["bridge/events.txt (fertige Arbeiten)"] --> Bridge
    Bridge --> Orders["rin_orders.py classify (conf >= 0.75, Whitelist)"]
    Bridge --> Core["rin_core.py RinBrain (Prompt v4 / v5, Prüfungen, Neugenerierung)"]
    Bridge --> Mind["rin_mind.py (Beziehung, Stimmung, Erinnerungen, Versprechen)"]
    Bridge --> Danger["rin_danger.py (Gefahrenstufe 0-3)"]
    Orders --> Ollama["Ollama: Gemma 4 E4B heretic (GPU)"]
    Core --> Ollama
    Bridge --> In["bridge/in.txt: N say hex:... / Befehle aus der Whitelist"]
    Bridge --> TTS["rin_tts.py Speaker (Silero v5_5_ru, CPU)"]
    In --> Mod["Mod Stay With Me (Drittanbieter, nicht enthalten)"]
    Mod --> Out
```

**Dateiprotokoll (aus den Kommentaren im Brückencode):** Die Mod fragt `in.txt` ca. 6-mal pro Sekunde ab; eine Zeile `<N> <cmd> <args>` läuft einmal, wenn `N` größer als die zuletzt bestätigte Nummer ist; die Mod kürzt die Datei nie und überspringt alte Zeilen beim Laden. Die Mod aktiviert die Dateibrücke nur, wenn `in.txt` beim Laden des Spielstands existierte. Ergebnisse erscheinen in `out.txt` (`ack`/`result`), und die Brücke protokolliert „Mod hat Befehl N ausgeführt“.

**Ablauf für eine Zeile:** neue Zeilen in `chat.txt` (oder Mikrofontext) → Prüfung auf Rufen/Flüstern → `rin_orders.classify` → bei einem Befehl mit Konfidenz ≥ 0,75 → Befehle in `in.txt` schreiben und auf das Ergebnis der Mod warten (bei heal/wash bis 2 s) → `RinBrain.respond` mit der Situation aus `out.txt`, dem Befehlszustand und dem Kontext von `rin_mind` → in Stücke teilen → je Stück: `say` in `in.txt` und gleichzeitig Silero-Ton → Pause, bis sie fertig ist → Speicher sichern (`rin_memory.json`, `rin_mind.json`).

**Codeumfang (neu gezählt am 3.12.2026):**

| Gruppe | Dateien | Zeilen |
|---|---|---|
| Kernmodule (`rin_bridge` 1591, `rin_mind` 1057, `rin_orders` 941, `rin_core` 606, `rin_danger` 431, `rin_tts` 391, `rin_voice` 345, `rin_tts_voices` 180, `reset_story` 89) | 9 | 5631 |
| Test- und Benchmark-Skripte | 10 | 1627 |
| Launcher (`.bat`/`.ps1`) | 9 | 466 |
| Installer (`rin_stt_install`, `rin_tts_install`, `rin_pull`) | 3 | 178 |
| Prompts (`rin_system_prompt*.txt`, v1/v3/v4/v5) | 4 | 193 |
| Alle `.py`-Dateien im Wurzelordner (inkl. ~58 einmaliger Diagnoseskripte) | 80 | 10 865 |

### 3.4 Installation, Start, Tests

Voraussetzungen: Windows, Python 3.11, Ollama mit `igorls/gemma-4-E4B-it-heretic-GGUF:Q4_K_M`, Project Zomboid (B42) mit aktivierter Mod Stay With Me, Mikrofon und Lautsprecher für die Stimme. Sprachabhängigkeiten installieren `rin_stt_install.py` und `rin_tts_install.py` (eine separate `requirements.txt` gibt es nicht).

```text
play_with_rin.bat                 empfohlen: Ollama -> Modell in VRAM -> Brücke -> Spiel
play_with_rin.bat -DryRun         Testlauf des Launchers, startet nichts
play_with_rin.bat -NoRinVoice     ohne Rins Stimme
start_rin_bridge.bat              nur Brücke (Stimme + PTT), Spiel selbst starten
start_rin_bridge_text.bat         nur Text: ohne Mikrofon und Stimme
python rin_bridge.py --dry-run <chat.txt> --dry-out <out.txt>   ohne Spiel, nur Dateien
python rin_bridge.py --orders off | --mind off | --tts off | --stt-model turbo | --ptt x2
reset_story.bat                   „Geschichte neu beginnen“ (Speicher wird gesichert)
```

Die Tests sind **Skripte, kein unittest**; die meisten brauchen ein laufendes Ollama mit dem Modell (die Sprachtests auch Mikrofon und Audio):

```text
python rin_orders_test.py         Befehlsklassifikation -> orders_test_report.json
python rin_mind_test.py           Rins Verstand (live); --offline = nur Offline-Prüfungen
python rin_core_test.py           A/B alter Prompt v3 gegen rin_core v4
python bench_latency.py old|new   Latenz: v4-Pfad gegen rin_mind-Pfad
python replay_test.py <Label>     echte schwierige Zeilen durch die Trockenbrücke
start_rin_voice_test.bat          interaktiver Spracherkennungstest (small/turbo)
start_rin_tts_test.bat            Silero-/XTTS-Stimmen anhören
```

**Was für dieses Handbuch geprüft wurde.** Auf einer Kopie des Codes unter Linux (Python 3.13) ergab `python rin_mind_test.py --offline` **46/46 OK**. Live-Tests wurden nicht ausgeführt: Brücke und Ollama auf dem PC des Eigentümers wurden nicht angefasst. Die letzten gespeicherten Berichte (8. Oktober 2026): Befehle 200/200, 0 falsche Befehle (Median 134 ms); `rin_mind_test` 63/0; Erkennung `small` 1,71 s / `turbo` 6,5 s pro Satz; Latenz-Benchmark Median 0,345 s (v4) und 0,595 s (v5 mit Verstand). Laut Notizen des Eigentümers liegt eine typische erste Antwort auf kurze Zeilen bei ~0,25–0,45 s.

### 3.5 Glossar

- **NPC-Begleiter** — eine vom Spiel gesteuerte Figur, die den Spieler begleitet.
- **Stay With Me** — eine Drittanbieter-Mod für Project Zomboid, die den NPC-Begleiter und die Dateibrücke liefert; nicht Teil dieses Projekts.
- **Dateibrücke (file bridge)** — Austausch der Textdateien `chat.txt`/`in.txt`/`out.txt`/`events.txt` statt Eingriff in den Spielprozess.
- **Ollama** — lokaler Server zum Ausführen von Sprachmodellen; API unter `127.0.0.1:11434`.
- **Gemma 4 E4B heretic, GGUF Q4_K_M** — kompaktes Sprachmodell (Variante ohne Standard-Ablehnungen), für die GPU auf 4 Bit quantisiert.
- **Systemprompt v4/v5** — die Anweisung, die Rin festlegt; v5 = v4 + Innenleben und versteckte Tag-Zeile.
- **Neugenerierung (Reroll)** — erneute Anfrage mit neuem Seed, wenn eine Antwort Regeln bricht oder sich wiederholt.
- **Seed / Temperatur** — Startwert des Zufalls / wie „kreativ“ die Antwort ist.
- **Logprobs, Konfidenz** — Token-Wahrscheinlichkeiten; hier, wie sicher sich das Modell beim Befehlslabel ist.
- **Whitelist** — vollständige Liste erlaubter Befehle; alles andere ist verboten.
- **STT (Speech-to-Text), faster-whisper** — Sprache in Text umwandeln; eine CTranslate2-Implementierung von Whisper.
- **PTT (Push-to-Talk)** — Aufnahme nur, solange eine Taste gehalten wird.
- **TTS (Text-to-Speech), Silero, XTTS v2** — Sprachsynthese; Silero ist auf der CPU schnell, XTTS v2 klont Stimmen (auf der CPU langsam).
- **Sprechblase** — Text über dem Kopf einer Figur im Spiel.
- **Trockenlauf (dry run)** — Lauf mit Dateien, ohne Spiel.
- **VRAM** — Grafikspeicher; das Modell wird vor dem Spielstart dort geladen.

### 3.6 Einschränkungen und was nicht umgesetzt wurde

- **Die Original-Mod „Stay With Me“ stammt von Dritten und ist NICHT enthalten und wird nicht weiterverbreitet.** Ihre Lizenz verbietet das erneute Hochladen von Code oder veränderten Kopien, erlaubt aber Änderungen für den persönlichen Gebrauch. Rin companion ist daher eine **private lokale Brücke, nicht zur öffentlichen Veröffentlichung bestimmt**; weder diese Beschreibung noch der Code kommen auf GitHub.
- Ohne die Mod tut die Brücke nichts: alle Handlungen Rins führt die Mod aus. Die erweiterten Befehle brauchen die private lokale Mod-Kopie (siehe 3.2, Schritt 11), die ebenfalls nicht verbreitet wird.
- Rin antwortet nur auf Russisch (im Prompt festgelegt); die Spracherkennung ist auf Ukrainisch/Surschyk eingestellt.
- Das Modell vergisst manchmal die v5-Tag-Zeile (dann wird die Antwort unverändert genommen); der Verstand kostet ~0,25 s Latenz.
- Manche Signale sind indirekt: „Spieler schleicht“ wird aus einer Animation abgeleitet; genaue Zombiezahlen jenseits von 15 Feldern und die Richtung einer Horde sind ohne Mod-Änderungen nicht verfügbar (`PLANS_UA.txt`).
- Die Launcher enthalten absolute Pfade des Autorenrechners (z. B. den Python-3.11-Pfad); auf einem anderen PC müssen sie angepasst werden.
- Die Tests hängen von einem laufenden Ollama ab und sind nicht als unittest aufgebaut; im Wurzelordner liegen viele einmalige Diagnoseskripte und Logs.
- **Geplant, noch nicht umgesetzt:** XTTS-Stimme im Live-Spiel (XTTS v2 ist installiert und separat gemessen, die Brücke nutzt aber Silero; geplant ist ein GPU-Test, der E4B nicht stört); Flüster-Effekt (Code in `rin_danger.shape` vorhanden, deaktiviert); positionsabhängige Stimme; Beziehungszuwachs durch gesprochenes Lob über die Mod. Die Whisper-Spracheingabe ist **bereits umgesetzt** (faster-whisper, CPU); weitere Verbesserungen der Erkennung sind geplant.

---

## 4. Примітки щодо перевірки / Verification notes / Prüfhinweise

| | Українська | English | Deutsch |
|---|---|---|---|
| Тести / Tests | `rin_mind_test.py --offline`: 46/46 на копії (Linux, Python 3.13); живі тести не запускались | `rin_mind_test.py --offline`: 46/46 on a copy (Linux, Python 3.13); live tests were not run | `rin_mind_test.py --offline`: 46/46 auf einer Kopie (Linux, Python 3.13); Live-Tests nicht ausgeführt |
| Звіти / Reports | Збережені звіти від 8.10.2026, тобто старші за `rin_orders.py` (11.10) і `rin_bridge.py` (2.12) | Saved reports are from 8 Oct 2026, older than `rin_orders.py` (11 Oct) and `rin_bridge.py` (2 Dec) | Gespeicherte Berichte vom 8.10.2026, älter als `rin_orders.py` (11.10.) und `rin_bridge.py` (2.12.) |
| Whisper | Голосовий ввід уже реалізовано (faster-whisper small/turbo), а не лише заплановано | Voice input is already implemented (faster-whisper small/turbo), not only planned | Spracheingabe ist bereits umgesetzt (faster-whisper small/turbo), nicht nur geplant |
| Мод / Mod | Оригінальний мод не змінено, але розширені накази потребують приватної локальної копії мода | The original mod is unchanged, but the extended orders need a private local mod copy | Die Original-Mod ist unverändert, die erweiterten Befehle brauchen aber eine private lokale Mod-Kopie |
| README_UA | Пише про тест наказів «~140 фраз» і короткий список команд; код і звіт: 200 фраз і ширший білий список | Says "~140 phrases" for the order test and lists fewer commands; code and report: 200 phrases and a wider whitelist | Nennt „~140 Sätze“ für den Befehlstest und weniger Befehle; Code und Bericht: 200 Sätze und breitere Whitelist |
| Затримка / Latency | Медіана 0,345 с (v4) / 0,595 с (v5 з розумом); ~0,25–0,45 с — з нотаток власника | Median 0.345 s (v4) / 0.595 s (v5 with the mind); ~0.25–0.45 s is from the owner's notes | Median 0,345 s (v4) / 0,595 s (v5 mit Verstand); ~0,25–0,45 s stammt aus den Notizen des Eigentümers |

Вихідні файли мосту і файли гри цим описом не змінено. / No bridge source files or game files were changed by this write-up. / Durch diese Beschreibung wurden keine Brücken- oder Spieldateien geändert.
