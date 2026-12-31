<div align="center">

# Anti**LOSE**

**Movement external для Counter-Strike 2**

Один portable `.exe`. Генерирует ввод на уровне Windows и читает официальную телеметрию GSI.  
**Не читает память игры. Не инжектится в процесс.**

[![release](https://img.shields.io/github/v/release/Dan1il-code/antilose.cheat.dan1il.team.github.io?color=ff2a2a&label=latest&style=for-the-badge)](https://github.com/Dan1il-code/antilose.cheat.dan1il.team.github.io/releases/latest)
[![downloads](https://img.shields.io/github/downloads/Dan1il-code/antilose.cheat.dan1il.team.github.io/total?color=59c26f&style=for-the-badge)](https://github.com/Dan1il-code/antilose.cheat.dan1il.team.github.io/releases)
![platform](https://img.shields.io/badge/windows-10%20%2F%2011-4aa3ff?style=for-the-badge)
![python](https://img.shields.io/badge/python-3.13%20x64-e8a33d?style=for-the-badge)

[Скачать](https://github.com/Dan1il-code/antilose.cheat.dan1il.team.github.io/releases/latest/download/AntiLOSE.zip) ·
[Сайт](https://dan1il-code.github.io/antilose.cheat.dan1il.team.github.io/) ·
[Telegram](https://t.me/antilose_tg) ·
[Discord](https://discord.gg/DFPu8rUNxr)

</div>

---

> [!WARNING]
> Это автоматизация ввода, дающая преимущество в соревновательной игре. Использование в матчмейкинге **может привести к блокировке аккаунта**. Проект распространяется в образовательных целях, ответственность на пользователе.

## Что это

| Делает | Не делает |
|---|---|
| Синтезирует нажатия клавиш и мыши через `SendInput` | Не читает и не пишет память процесса |
| Отслеживает физический ввод низкоуровневым хуком | Не инжектит DLL в игру |
| Рисует оверлеи поверх окна | Не определяет позиции противников |
| Принимает JSON от Game State Integration | Не наводится на цель — аимбота нет |
| Меняет настройки Windows (разрешение, sens) | Нет триггербота по пикселям и RCS |

## Содержание

- [Быстрый старт](#быстрый-старт)
- [Возможности](#возможности)
- [Требования](#требования)
- [Установка из исходника](#установка-из-исходника)
- [Файлы и папки](#файлы-и-папки)
- [Управление](#управление)
- [Разбор фич](#разбор-фич)
- [Скрипты](#скрипты)
- [API](#api)
- [Конфиги](#конфиги)
- [Сборка exe](#сборка-exe)
- [Проблемы и решения](#проблемы-и-решения)

---

## Быстрый старт

1. Скачай [`AntiLOSE.zip`](https://github.com/Dan1il-code/antilose.cheat.dan1il.team.github.io/releases/latest/download/AntiLOSE.zip) и распакуй в папку **без кириллицы в пути**.
2. Запусти `AntiLOSE.exe` **от имени администратора** — иначе мышиные фичи не включатся.
3. В лоадере: `CHEAT SELECTION → cs2`, затем **load**.
4. Зайди в CS2 и нажми <kbd>Insert</kbd>.

Python для готового exe не нужен. Папки `resources/`, `configs/`, `scripts/` создаются сами.

## Возможности

### Movement

| Фича | Описание |
|---|---|
| **bhop** | 6 режимов: `superfast` / `fast` / `standard` / `slow` / `stable` / `custom`. Прыгает только пока держишь <kbd>Space</kbd> |
| **snap-tap** | SOCD: при A+D или W+S активной остаётся последняя нажатая клавиша |
| **auto-stop** | Отпустил WASD — противоположная клавиша жмётся столько же, потолок 100 мс |

### Input

| Фича | Описание |
|---|---|
| **auto-shoot** | Держишь ЛКМ — клики спамятся сами. Физическое зажатие определяется хуком, не `GetAsyncKeyState` |
| **auto-revolver** | Триггер ЛКМ/ПКМ → очередь вторичным огнём R8. Активация `always` / `toggle` / `hold` |
| **anti-hit** | По бинду дёргает камеру `left` / `right` / `up` / `down` и возвращает через кадр |

### Visual

| Фича | Описание |
|---|---|
| **crosshair** | Оверлейный прицел: 6 стилей, длина, толщина, зазор, точка, обводка, прозрачность, смещение |
| **watermark** | `AntiLOSE \| ник \| fps \| ms \| часы` в углу. Клик сквозь, виден только при фокусе CS2 |
| **темы** | `dark` / `newyear` / `frost`. В новогодней — снег и гирлянда |
| **докирование** | Панель меню: `top` / `bottom` / `left` / `right` |

### System

| Фича | Описание |
|---|---|
| **tweek (GSI)** | bomb timer, kill say, kill sound, round alert, anti-AFK, FPS limit |
| **upscaler** | Снижает разрешение стола, монитор растягивает. Восстановление при выходе |
| **frame generation** | Оверлейная интерполяция кадров оптическим потоком (`x2`…`x6`, `custom`) |
| **скрипты** | Lua-песочница `.allua` и полноценные `.py` модули |
| **конфиги** | `.alcfg` в JSON + автосохранение последнего запуска |
| **Discord RPC** | «Browsing a loader…» → «Playing CS2 with AntiLOSE External» |

### Fun

| Фича | Описание |
|---|---|
| **SoundPad** | Проигрывание `wav` / `flac` / `ogg` / `mp3` в выбранное устройство |
| **Voice Changer** | Микрофон в реальном времени: `deep`, `high`, `robot`, `radio`, `echo` |

## Требования

- Windows 10 / 11 x64
- Права администратора — для `WH_MOUSE_LL` хука
- CS2 в **оконном / borderless** режиме для оверлеев (FG, crosshair)
- [VB-Audio Virtual Cable](https://vb-audio.com/Cable/) — только для вкладки fun

## Установка из исходника

```bat
:: обязательное
pip install keyboard psutil pillow

:: frame generation
pip install numpy opencv-python pygame

:: fun: SoundPad + Voice Changer
pip install sounddevice soundfile numpy

:: Discord Rich Presence
pip install pypresence

:: SVG-иконки (иначе положи .png рядом)
pip install cairosvg

python loader.py
```

Параметры запуска CS2 (Steam → Свойства):

```
-console -high -allow_third_party_software +engine_no_focus_sleep 0 -netconport 2121 -condebug
```

> [!NOTE]
> Флаг `-netconport` в текущей CS2 **не поднимает TCP-консоль** — в `netstat` у процесса игры нет `LISTENING`. Оставь его, но kill say работает через cfg + `exec`, а не по сети. GSI работает независимо.

## Файлы и папки

```
AntiLOSE/
├── AntiLOSE.exe
├── resources/
│   ├── al.svg / al.png
│   ├── cs2.svg / cs2.png
│   ├── csgo.svg / csgo.png
│   ├── PresentMon.exe        # опционально, для bhop stable
│   └── _cache/               # рендеры svg
├── configs/
│   ├── default.alcfg
│   └── _last.alcfg           # автосейв
├── scripts/
│   ├── example.allua
│   ├── example.py
│   └── lib/                  # свои модули, добавляется в sys.path
└── antilose_err.log
```

Профиль пользователя:

```
%APPDATA%\.antilose\
├── profile.json              # ник, игра, autostart
└── sounds\                   # файлы для SoundPad
```

Ник и выбранная игра переживают пересборку и перенос папки.

## Управление

| Клавиша | Действие |
|---|---|
| <kbd>Insert</kbd> | Открыть / закрыть меню (переназначается) |
| <kbd>Esc</kbd> | Отмена при переназначении клавиши |
| <kbd>Space</kbd> | Триггер bhop, пока зажат |
| <kbd>ЛКМ</kbd> | Триггер auto-shoot / auto-revolver |
| <kbd>C</kbd> | Бинд auto-revolver по умолчанию |
| <kbd>X</kbd> | Бинд anti-hit по умолчанию |

Мышиные фичи работают **только когда меню закрыто и CS2 в фокусе**.

## Разбор фич

### bhop

| Режим | hold | gap |
|---|---|---|
| `superfast` | 10 мс | 10 мс |
| `fast` | 18 мс | 18 мс |
| `standard` | 35 мс | 35 мс |
| `slow` | 70 мс | 70 мс |
| `stable` | 1.5 кадра | 1.5 кадра |
| `custom` | 1.5 кадра | 1.5 кадра |

`stable` берёт **реальный FPS** из `PresentMon.exe` (положи рядом с exe или в `resources/`). Без PresentMon — частота монитора, строка статуса становится жёлтой. `custom` берёт FPS из поля (20…1000).

Задержка считается от кадра: `hold = 1.5 / fps`, `gap = 1.5 / fps`, зажато в 4…120 мс. Если прыжки теряются — подними `HOLD_FRAMES` до `2.0`.

### snap-tap и auto-stop

**Взаимоисключимы.** Включение одной гасит другую — иначе они конфликтуют на одних клавишах.

### auto-shoot

Пауза 8…500 мс. Физическое зажатие ЛКМ определяется хуком `WH_MOUSE_LL` с фильтром `LLMHF_INJECTED`, поэтому наши же инъекции не воспринимаются как нажатие пользователя. Без прав админа фича **откажется включаться** и напишет причину красным.

На автоматах эффект почти нулевой — скорострельность упирается в оружие. Заметно на пистолетах и полуавтоматах.

### auto-revolver

| Параметр | Значения |
|---|---|
| пауза | 20…600 мс (по умолчанию 150) |
| триггер | `lmb` / `rmb` |
| активация | `always` / `toggle` / `hold` |

> [!CAUTION]
> ПКМ у другого оружия — это прицел (AWP/SSG/AUG), тяжёлый удар (нож), смена броска (гранаты). Ставь `hold` или `toggle`, если носишь не только R8. Разброс быстрого режима огромный — только близкая дистанция.

Гасит `auto-shoot` при включении.

### anti-hit

| Параметр | Значения |
|---|---|
| режим | `toggle` / `hold` |
| сторона | `left` / `right` / `up` / `down` |
| поворот | 50…4000 px |
| интервал | 1…2000 мс |

Возврат считается от кадра: measured FPS через PresentMon, иначе частота монитора.

> [!IMPORTANT]
> Это дёргает **камеру**, а не хитбокс. Неуязвимости не даёт. Yaw крутится по кругу и возвращается точно, а pitch зажат на ±89° — большой вертикальный флик упрётся в потолок и уведёт прицел. Поэтому для `up` / `down` действует лимит **1200 px**, он показывается в статусе.

### crosshair

Стили: `cross`, `dot`, `cross+dot`, `t-shape`, `circle`, `circle+dot`. Живое превью в меню. Оверлей клик-сквозной, при смене разрешения сам перецентрируется.

### tweek (GSI)

CS2 сама отправляет JSON на `127.0.0.1:1337`. Конфиг ставится автоматически:

```
...\Counter-Strike Global Offensive\game\csgo\cfg\gamestate_integration_antilose.cfg
```

После установки конфига CS2 нужно перезапустить. `buffer 0` и `throttle 0` дают минимальную задержку пакета.

| Функция | Источник | Точность |
|---|---|---|
| bomb timer | `round.bomb = planted` | десятки мс |
| kill say / sound | `match_stats.kills++` | событие |
| round alert | `round.phase = live` | событие |
| hp / armor / money | `player.state` | пакет |

**Как уходит kill say:** лоадер пишет `antilose_say.cfg`, открывает консоль твоей клавишей, вставляет `exec antilose_say` через буфер обмена, <kbd>Enter</kbd>, закрывает консоль. Занимает ~0.12 с. Если консоль не открылась — сообщение уходит прямо в чат клавишами.

Символ `;` вырезается из текста: в консоли CS2 он разделяет команды.

### fun: SoundPad и Voice Changer

Маршрутизация звука:

```
AntiLOSE → CABLE Input → CABLE Output → CS2 (голосовой чат)
```

В лоадере выбери вывод **CABLE Input**, в настройках CS2 микрофон — **CABLE Output**. Без кабеля звук слышишь только ты.

| Пресет | Обработка | Артефакты |
|---|---|---|
| `deep` | высота ×0.78 | возможны |
| `high` | высота ×1.32 | возможны |
| `robot` | кольцевая модуляция 55 Гц | нет |
| `radio` | полоса + tanh-перегруз | нет |
| `echo` | короткое эхо 0.35 | нет |
| `off` | сквозной сигнал | нет |

`deep` / `high` меняют высоту блочным ресемплом без фазового вокодера — на длинной сессии возможны щелчки и дрейф задержки. Для чистого результата используй `robot` / `radio` / `echo`.

### Темы

| Тема | Палитра | Снег | Гирлянда |
|---|---|---|---|
| `dark` | тёмная, красный акцент | — | — |
| `newyear` | ночная синь, золото | да | да |
| `frost` | светлая | да | — |

Снег и гирлянда показываются только когда открыт лоадер или меню. Поверх игры ничего не рисуется.

## Скрипты

Два формата, один API. Управление — вкладка `scripts`.

### `.allua` — песочница

```python
def on_load(api):
    api.log("lua script started")

def on_tick(api):
    if api.in_game and api.pressed("space"):
        api.bhop(True)
    api.sleep(0.02)

def on_key(api, key, down):
    if down and key == "f":
        api.mode("fast")
    if down and key == "g":
        api.bhop(False)

def on_unload(api):
    api.log("bye")
```

Обычные `def`, но без импортов и файлов. В пространстве имён только `math`, объект `api` и безопасный набор встроенных функций. Тик — отдельный поток с шагом 20 мс.

### `.py` — модуль

```python
import time
import random

def main(api):
    api.log("function script started")
    while not api.should_stop():
        if api.in_game:
            api.bhop(True)
            api.mode(random.choice(["fast", "standard"]))
        time.sleep(0.5)

def on_unload(api):
    api.bhop(False)
    api.log("stopped")
```

Импорты разрешены: stdlib, `keyboard`, `psutil`, `PIL` и всё установленное в окружении. Папка `scripts/lib/` добавляется в `sys.path`.

> [!CAUTION]
> Function-скрипт выполняет **любой код с правами твоего ПК**. Запускай только то, что написал сам или проверил. Лоадер спросит подтверждение.

## API

### Состояние

| Метод | Возврат | Описание |
|---|---|---|
| `api.in_game` | `bool` | CS2 запущен и в фокусе |
| `api.menu_open` | `bool` | Открыто ли меню |
| `api.menu_key()` | `str` | Текущая клавиша меню |
| `api.pressed(key)` | `bool` | Физически зажата клавиша, без наших инъекций |
| `api.lmb()` | `bool` | Физически зажата ЛКМ |
| `api.should_stop()` | `bool` | `True` после нажатия stop |
| `api.nick` / `api.version` | `str` | Ник из профиля и версия билда |

### Ввод

| Метод | Описание |
|---|---|
| `api.press(key, ms=30)` | Нажать и отпустить через ms |
| `api.hold(key)` / `api.release(key)` | Зажать / отпустить вручную |
| `api.log(*text)` | Текст в статусе скрипта |
| `api.sleep(sec)` | Пауза, интерфейс не блокирует |

### Фичи

| Метод | Описание |
|---|---|
| `api.bhop(on=None)` | Без аргумента — состояние, с аргументом — вкл/выкл |
| `api.snaptap(on=None)` | То же для snap-tap |
| `api.autostop(on=None)` | То же для auto-stop |
| `api.autoshoot(on, ms)` | Спам ЛКМ, 8…500 мс |
| `api.autorevolver(on, ms)` | Очередь вторичным огнём, 20…600 мс |
| `api.antihit(on, **kw)` | `mode`, `dir`, `px`, `interval`, `key` |
| `api.antihit_active(on)` | Принудительно включить/снять дёрг |
| `api.mode(name=None)` | Режим bhop |
| `api.modes()` | Список режимов |
| `api.bhop_fps(n=None)` | FPS для `custom`, 20…1000 |
| `api.cs2_fps()` | Измеренный FPS |
| `api.fps_source()` | `presentmon` или `hz` |
| `api.jumps()` | Счётчик прыжков |

### Оформление и система

| Метод | Описание |
|---|---|
| `api.crosshair(on, **kw)` | `style`, `size`, `thick`, `gap`, `dot`, `color`, `alpha`, `ox`, `oy` |
| `api.dock(where)` | `top` / `bottom` / `left` / `right` |
| `api.theme(name)` | `dark` / `newyear` / `frost` |
| `api.fg(on=None)` / `api.fg_mode(name)` | Frame generation |
| `api.upscaler(on=None)` / `api.ups_mode(name)` | Разрешение стола |

### tweek и fun

| Метод | Описание |
|---|---|
| `api.tweek(on=None)` | Включить GSI-подсистему |
| `api.tweek_cmd(*c)` | Команды в консоль, если соединение есть |
| `api.say(text)` | Сообщение в чат: cfg + exec, иначе клавишами |
| `api.bomb_left()` | Секунд до взрыва по GSI |
| `api.knife_switch()` | Смена руки ножа |
| `api.bomb_drop()` | Выбросить бомбу |
| `api.long_jump()` | Crouch-jump с таймингом |
| `api.jumpthrow()` | Прыжок + отпускание ЛКМ |
| `api.soundpad(name)` | Без аргумента — список файлов, с аргументом — play |
| `api.voice(on, preset)` | Voice Changer |

## Конфиги

Формат `.alcfg` — обычный JSON в папке `configs/`. Последний запуск автосохраняется в `_last.alcfg` и восстанавливается сам.

```json
{
  "version": "1.1 BETA",
  "nickname": "dan1il",
  "menu_key": "insert",
  "theme": "dark",
  "dock": "top",
  "bhop": true,
  "mode": "standard",
  "bhop_fps": 144,
  "snaptap": false,
  "autostop": true,
  "autostop_cap_ms": 100,
  "autoshoot": false,
  "autoshoot_ms": 30,
  "autorevolver": false,
  "autorevolver_ms": 150,
  "autorevolver_trigger": "lmb",
  "autorevolver_arm": "hold",
  "antihit": false,
  "antihit_dir": "right",
  "antihit_px": 1200,
  "antihit_interval": 120,
  "crosshair": {
    "on": true, "style": "cross", "color": "#00ff66",
    "size": 8, "thick": 2, "gap": 4, "dot": 2,
    "outline": true, "alpha": 100, "ox": 0, "oy": 0
  },
  "tweek": true,
  "tw_kill_say": false,
  "tw_kill_text": "antilose",
  "scripts": []
}
```

Загрузка — вкладка `configs` → выбери имя → **load**. Скрипты из конфига автоматически не стартуют.

Интерактивный сборщик конфига есть на [сайте](https://dan1il-code.github.io/antilose.cheat.dan1il.team.github.io/) — крутилки применяются мгновенно, JSON скачивается готовым файлом.

## Сборка exe

```bat
pip install pyinstaller keyboard psutil pillow
pip install numpy opencv-python pygame pypresence

python -m PyInstaller --onefile --noconsole --clean --noupx ^
  --name AntiLOSE ^
  --icon=logo.ico ^
  --add-data "logo.ico;." ^
  --add-data "resources;resources" ^
  --hidden-import=PIL._tkinter_finder ^
  --hidden-import=pypresence ^
  --collect-submodules pypresence ^
  loader.py
```

| Флаг | Зачем |
|---|---|
| `--uac-admin` | Запрос прав админа при каждом запуске |
| `--collect-all cairosvg` | SVG-иконки внутри exe |
| `--collect-submodules pypresence` | Discord RPC не отвалится в сборке |
| `--collect-all sounddevice --collect-all soundfile` | Вкладка fun в собранном exe |
| `--add-data "resources;resources"` | Иконки зашиты, внешние имеют приоритет |
| `--noupx` | Меньше ложных срабатываний антивируса |

Рядом лежит `build.bat` — ставит зависимости, генерирует `logo.ico`, собирает и пакует `dist\AntiLOSE.zip`.

## Проблемы и решения

<details>
<summary><b>Нужен ли запуск от администратора?</b></summary>

Да, для мышиных фич. `auto-shoot`, `auto-revolver` и `anti-hit` используют `WH_MOUSE_LL`, который без прав не устанавливается. Клавиатурные фичи обычно работают и без админа, но хук ввода может не видеть игру.
</details>

<details>
<summary><b>Вместо иконок квадраты «AL» и «CS2»</b></summary>

Нет ни рабочего SVG-рендерера, ни PNG. Положи `al.png`, `cs2.png`, `csgo.png` в `resources/`, либо `pip install cairosvg`.

Ошибка `cannot import desired renderPM backend rlPyCairo` означает, что `svglib` установлен, но у `reportlab` нет бэкенда отрисовки. Лечится `pip install rlPyCairo pycairo` или просто переходом на PNG.
</details>

<details>
<summary><b>netcon не подключается</b></summary>

В текущей CS2 флаг `-netconport` не поднимает TCP-сервер — в `netstat -ano | findstr <pid>` нет ни одной строки `LISTENING`. Это ограничение игры, не баг лоадера. Поэтому kill say идёт через cfg + `exec`. GSI при этом работает независимо.
</details>

<details>
<summary><b>auto-shoot стреляет, когда кнопка не зажата</b></summary>

Так было в старой версии: цикл определял зажатие через `GetAsyncKeyState`, который не различает наши инъекции и палец. Сейчас физическое состояние берётся из хука с фильтром `LLMHF_INJECTED` плюс страховка по реальному отпусканию. Обнови файл.
</details>

<details>
<summary><b>anti-hit up/down уводит прицел</b></summary>

Pitch в CS2 зажат на ±89°. Большой вертикальный флик упирается в потолок, и возврат не восстанавливает исходный угол. Для `up`/`down` действует лимит 1200 px — он показывается в статусе.
</details>

<details>
<summary><b>Тиммейты не слышат SoundPad и Voice Changer</b></summary>

Нужен [VB-Audio Virtual Cable](https://vb-audio.com/Cable/). В лоадере выбери вывод `CABLE Input`, в настройках CS2 микрофон — `CABLE Output`. Без кабеля звук идёт только в твои наушники.
</details>

<details>
<summary><b>Discord не показывает активность</b></summary>

Пока `DISCORD_CLIENT_ID` состоит из нулей, RPC выключен. Создай приложение на [портале разработчиков](https://discord.com/developers/applications), впиши Application ID, загрузи картинку с ключом `logo` в Rich Presence → Art Assets и включи «Activity Status» в настройках приватности Discord.
</details>

<details>
<summary><b>bhop stable показывает жёлтую строку</b></summary>

Не найден `PresentMon.exe`, идёт откат на частоту монитора. Скачай [PresentMon](https://github.com/GameTechDev/PresentMon), положи рядом с exe или в `resources/`. ETW требует прав администратора.
</details>

<details>
<summary><b>Где логи</b></summary>

`antilose_err.log` рядом с exe. Туда пишутся все исключения Tkinter, ошибки хуков, GSI, рендера иконок и RPC.
</details>

<details>
<summary><b>SmartScreen / антивирус ругается</b></summary>

SmartScreen на неподписанный exe: «Подробнее» → «Выполнить в любом случае». Антивирусы иногда дают ложное срабатывание на PyInstaller — это ожидаемо, флаг `--noupx` снижает частоту.
</details>

## Ссылки

- [Сайт и документация](https://dan1il-code.github.io/antilose.cheat.dan1il.team.github.io/)
- [Releases](https://github.com/Dan1il-code/antilose.cheat.dan1il.team.github.io/releases)
- [Прямая ссылка на последний билд](https://github.com/Dan1il-code/antilose.cheat.dan1il.team.github.io/releases/latest/download/AntiLOSE.zip)
- [Telegram](https://t.me/antilose_tg)
- [Discord](https://discord.gg/DFPu8rUNxr)

## Дисклеймер

Проект предоставляется исключительно в образовательных и исследовательских целях. Автор не несёт ответственности за неправомерное использование, блокировки аккаунтов или любой ущерб. Использование в матчмейкинге — на ваш страх и риск.

---

<div align="center">

**AntiLOSE** © 2026 · 1.1 BETA · movement external · by dan1il

</div>
