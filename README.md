<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AntiLOSE — README / документация</title>
<meta name="description" content="Полная документация AntiLOSE: установка, возможности, скрипты, API, сборка.">
<style>
:root{--bg:#0c0c0e;--panel:#131317;--card:#191920;--line:#26262e;--red:#ff2a2a;--red2:#ff5050;--amber:#e8a33d;--green:#59c26f;--txt:#e8e8ea;--dim:#77777f;--off:#33333c}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--txt);font-family:"Segoe UI",system-ui,sans-serif;line-height:1.65}
code,pre,.mono{font-family:Consolas,"Courier New",monospace}
a{color:inherit;text-decoration:none}
.wrap{max-width:980px;margin:0 auto;padding:0 22px}
header{position:sticky;top:0;z-index:50;background:rgba(12,12,14,.94);backdrop-filter:blur(10px);border-bottom:1px solid var(--line)}
.nav{display:flex;align-items:center;gap:16px;height:58px;flex-wrap:wrap}
.brand{font-weight:800;font-size:17px}
.brand span{color:var(--red)}
.nav nav{display:flex;gap:14px;flex-wrap:wrap}
.nav nav a{color:var(--dim);font-size:13px}
.nav nav a:hover{color:var(--txt)}
.nav .right{margin-left:auto;display:flex;gap:8px}
.btn{display:inline-flex;align-items:center;gap:8px;padding:8px 14px;border:1px solid var(--line);background:var(--card);color:var(--txt);font-size:13px;cursor:pointer}
.btn:hover{border-color:var(--red)}
.btn.red{background:var(--red);border-color:var(--red);color:#0d0d0f;font-weight:700}
.btn.red:hover{background:var(--red2)}
.hero{padding:60px 0 40px;text-align:center}
h1{font-size:clamp(34px,6vw,56px);font-weight:800;letter-spacing:-1px}
h1 em{font-style:normal;color:var(--red)}
.sub{color:var(--dim);max-width:640px;margin:12px auto 22px}
.badges{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;margin-bottom:22px}
.badges img{height:26px}
section{padding:44px 0;border-top:1px solid var(--line)}
h2{font-size:26px;font-weight:800;margin-bottom:6px}
h2 em{font-style:normal;color:var(--red)}
h3{font-size:17px;margin:18px 0 8px}
.lead{color:var(--dim);margin-bottom:20px;font-size:14.5px}
.grid{display:grid;gap:12px}
.g2{grid-template-columns:repeat(auto-fit,minmax(280px,1fr))}
.g3{grid-template-columns:repeat(auto-fit,minmax(240px,1fr))}
.card{background:var(--card);border:1px solid var(--line);padding:16px 18px}
.card .k{color:var(--red);font-size:11px;letter-spacing:1px;text-transform:uppercase;margin-bottom:6px}
.card p{color:var(--dim);font-size:13.5px}
table{width:100%;border-collapse:collapse;font-size:13.5px}
th,td{text-align:left;padding:9px 10px;border-bottom:1px solid var(--line);vertical-align:top}
th{color:var(--dim);font-size:11px;text-transform:uppercase;letter-spacing:.6px}
td.mono{color:var(--amber);white-space:nowrap}
td:last-child{color:var(--dim)}
.tblwrap{overflow-x:auto;border:1px solid var(--line);background:var(--card)}
pre{background:#08080a;border:1px solid var(--line);border-left:3px solid var(--red);padding:14px 16px;overflow-x:auto;font-size:13px;line-height:1.6;color:#d6d6da}
.codebox{margin:10px 0}
.codebox .top{display:flex;justify-content:space-between;align-items:center;background:var(--panel);border:1px solid var(--line);border-bottom:none;padding:6px 10px;font-size:11.5px;color:var(--dim)}
.copy{background:var(--off);border:none;color:var(--txt);padding:3px 10px;font-size:10.5px;cursor:pointer;font-family:Consolas,monospace}
.copy:hover{background:var(--red);color:#0d0d0f}
.copy.ok{background:var(--green);color:#0d0d0f}
.note{border-left:3px solid var(--amber);background:rgba(232,163,61,.07);padding:11px 14px;color:#e2cfa8;font-size:13.5px;margin:14px 0}
.note.red{border-color:var(--red);background:rgba(255,42,42,.07);color:#f0c3c3}
.note.green{border-color:var(--green);background:rgba(89,194,111,.07);color:#c8e6cf}
ol.steps{margin-left:20px;color:var(--dim);font-size:14px}
ol.steps li{margin:7px 0}
ol.steps b{color:var(--txt)}
footer{border-top:1px solid var(--line);padding:28px 0;color:var(--dim);font-size:12.5px}
.frow{display:flex;justify-content:space-between;gap:14px;flex-wrap:wrap}
.flinks{display:flex;gap:12px;flex-wrap:wrap}
.flinks a:hover{color:var(--red)}
@media(max-width:700px){.nav nav{display:none}}
</style>
</head>
<body>

<header><div class="wrap nav">
  <div class="brand">Anti<span>LOSE</span> · README</div>
  <nav>
    <a href="#features">возможности</a>
    <a href="#install">установка</a>
    <a href="#structure">файлы</a>
    <a href="#scripts">скрипты</a>
    <a href="#api">API</a>
    <a href="#build">сборка</a>
    <a href="#faq">faq</a>
  </nav>
  <div class="right">
    <a class="btn" href="https://github.com/Dan1il-code/antilose.cheat.dan1il.team.github.io" target="_blank">GitHub</a>
    <a class="btn" href="https://t.me/antilose_tg" target="_blank">TG</a>
    <a class="btn" href="https://discord.gg/DFPu8rUNxr" target="_blank">DS</a>
  </div>
</div></header>

<div class="hero wrap">
  <div class="badges">
    <img src="https://img.shields.io/github/v/release/Dan1il-code/antilose.cheat.dan1il.team.github.io?color=ff2a2a&label=latest&style=for-the-badge" alt="release">
    <img src="https://img.shields.io/github/downloads/Dan1il-code/antilose.cheat.dan1il.team.github.io/total?color=59c26f&style=for-the-badge" alt="downloads">
    <img src="https://img.shields.io/badge/windows-10%2F11-0078d6?style=for-the-badge&logo=windows" alt="windows">
    <img src="https://img.shields.io/badge/python-3.13-3776ab?style=for-the-badge&logo=python" alt="python">
  </div>
  <h1>Anti<em>LOSE</em></h1>
  <p class="sub">Movement External Cheat for Counter-Strike 2. Один portable exe, без чтения памяти игры: bhop, snap-tap, auto-stop, конфиги и своя система скриптов.</p>
  <a class="btn red" href="https://github.com/Dan1il-code/antilose.cheat.dan1il.team.github.io/releases/latest/download/AntiLOSE.zip">↓ Скачать AntiLOSE.zip</a>
</div>

<section id="overview"><div class="wrap">
  <h2>Обзор</h2>
  <p class="lead">AntiLOSE не читает и не пишет память игры, не трогает мышь и не целится — только автоматизирует клавиатурный ввод на уровне Windows. Распространяется одним .exe (Python ставить не нужно), со встроенной системой скриптов.</p>
  <div class="note red">Проект создан в образовательных целях. Использование в матчмейкинге — на ваш страх и риск.</div>
</div></section>

<section id="features"><div class="wrap">
  <h2>Возмож<em>ности</em></h2>
  <div class="grid g3">
    <div class="card"><div class="k">bhop</div><p>4 режима: superfast / fast / standard / slow. Реальные тайминги в миллисекундах.</p></div>
    <div class="card"><div class="k">snap-tap (SOCD)</div><p>При A+D или W+S активной остаётся только последняя нажатая клавиша.</p></div>
    <div class="card"><div class="k">auto-stop</div><p>После отпускания wasd столько же удерживается противоположная клавиша (потолок 100 мс).</p></div>
    <div class="card"><div class="k">configs</div><p>.alcfg профили в JSON — сохранение и загрузка настроек.</p></div>
    <div class="card"><div class="k">scripts</div><p>Два типа: Lua (.allua, песочница) и Function (.py, полный Python 3.13).</p></div>
    <div class="card"><div class="k">portable</div><p>Single-file PyInstaller; ресурсы меняются снаружи без пересборки.</p></div>
    <div class="card"><div class="k">game-aware</div><p>Фичи и меню работают только пока CS2 в фокусе; авто-пауза на Alt-Tab.</p></div>
  </div>
  <div class="note">Snap-Tap и Auto-Stop взаимоисключающие: включение одного автоматически гасит другое — иначе они дёргают одни и те же клавиши.</div>
</div></section>

<section id="install"><div class="wrap">
  <h2>Устано<em>вка</em></h2>
  <h3>Вариант 1 — готовый .exe (рекомендуется)</h3>
  <ol class="steps">
    <li>Скачай <b>AntiLOSE.zip</b> из <a href="https://github.com/Dan1il-code/antilose.cheat.dan1il.team.github.io/releases/latest" style="color:var(--red)">Releases</a>.</li>
    <li>Распакуй в любую папку.</li>
    <li>Запусти <b>AntiLOSE.exe</b> (лучше от имени администратора).</li>
    <li>В лоадере нажми карточку <b>Counter-Strike 2</b> → <b>Load</b>.</li>
    <li>Зайди в игру и жми <b>INSERT</b> — откроется меню.</li>
  </ol>
  <div class="note">Windows SmartScreen может ругаться на неподписанный exe: «Подробнее» → «Выполнить в любом случае». Антивирусы иногда дают ложное срабатывание на PyInstaller — это нормально.</div>

  <h3>Вариант 2 — запуск из исходников</h3>
  <div class="codebox"><div class="top"><span>bash</span><button class="copy">copy</button></div>
<pre># 1. Установи Python 3.13 x64 (галочка "Add to PATH")
# 2. Поставь зависимости
pip install keyboard psutil pillow

# 3. Запусти
python loader.py</pre></div>

  <h3>Вариант 3 — собрать свой .exe</h3>
  <div class="codebox"><div class="top"><span>bat</span><button class="copy">copy</button></div>
<pre>build.bat</pre></div>
  <p class="lead">Скрипт сам установит зависимости, сделает logo.ico из resources/al.png, соберёт single-file exe, зашьёт ресурсы внутрь и упакует всё в dist/AntiLOSE.zip.</p>
  <div class="codebox"><div class="top"><span>ручная команда PyInstaller</span><button class="copy">copy</button></div>
<pre>python -m PyInstaller --onefile --noconsole --clean --noupx ^
  --name AntiLOSE --icon=logo.ico ^
  --add-data "logo.ico;." ^
  --add-data "resources;resources" ^
  --hidden-import=PIL._tkinter_finder ^
  loader.py</pre></div>
  <div class="note">Для автоповышения прав при каждом запуске добавь флаг --uac-admin.</div>
</div></section>

<section id="structure"><div class="wrap">
  <h2>Структура <em>файлов</em></h2>
  <div class="codebox"><div class="top"><span>tree</span><button class="copy">copy</button></div>
<pre>AntiLOSE/
├── AntiLOSE.exe            # основной exe
├── resources/
│   ├── al.png              # 256×256 (логотип, можно заменить)
│   └── cs2.png             # 256×256 (иконка игры, можно заменить)
├── configs/
│   └── default.alcfg       # сохранённые профили (JSON)
├── scripts/
│   ├── example.allua       # Lua-скрипт
│   ├── example.py          # Function-скрипт (Python 3.13)
│   └── lib/                # свои модули для скриптов
└── antilose_err.log        # лог ошибок</pre></div>
  <p class="lead">Папки создаются автоматически рядом с exe. Внешние resources/ имеют приоритет над зашитыми — логотип меняется без пересборки.</p>
</div></section>

<section id="scripts"><div class="wrap">
  <h2>Система <em>скриптов</em></h2>
  <p class="lead">Папка scripts/ рядом с exe. Управление: меню → вкладка scripts.</p>

  <h3>1. Lua-скрипт (.allua)</h3>
  <p class="lead">Событийный, в песочнице. Пишешь обычные Python-функции def, но без импортов и доступа к файлам. Доступны math и объект api.</p>
  <div class="codebox"><div class="top"><span>scripts/my_bhop.allua</span><button class="copy">copy</button></div>
<pre>def on_load(api):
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
    api.log("bye")</pre></div>
  <p class="lead">Хендлеры: on_load(api), on_tick(api), on_key(api, key, down), on_unload(api).</p>
  <div class="note">Песочница бытовая, не защита от вредоносного кода. Всё равно смотри, что запускаешь.</div>

  <h3>2. Function-скрипт (.py)</h3>
  <p class="lead">Полноценный модуль Python 3.13. Точка входа — main(api), работает в отдельном потоке. Импорты разрешены (stdlib + keyboard, psutil, PIL).</p>
  <div class="codebox"><div class="top"><span>scripts/my_auto.py</span><button class="copy">copy</button></div>
<pre>import time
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
    api.log("stopped")</pre></div>
  <div class="note red">Function-скрипт выполняет любой код с правами твоего ПК. Запускай только то, что написал сам или проверил. Лоадер спросит подтверждение.</div>
  <div class="note green">Нужен свой модуль? Положи чистый .py в scripts/lib/ — эта папка добавлена в путь импорта.</div>
</div></section>

<section id="api"><div class="wrap">
  <h2>API объекта <em>api</em></h2>
  <p class="lead">Один и тот же объект передаётся в оба типа скриптов.</p>
  <div class="tblwrap"><table>
    <tr><th>метод</th><th>возврат</th><th>описание</th></tr>
    <tr><td class="mono">api.log(*text)</td><td class="mono">—</td><td>Текст в статусе скрипта в меню.</td></tr>
    <tr><td class="mono">api.sleep(sec)</td><td class="mono">—</td><td>Пауза в секундах, интерфейс не блокирует.</td></tr>
    <tr><td class="mono">api.should_stop()</td><td class="mono">bool</td><td>True, когда нажали Stop. Проверяй в цикле.</td></tr>
    <tr><td class="mono">api.in_game</td><td class="mono">bool</td><td>CS2 запущен и в фокусе.</td></tr>
    <tr><td class="mono">api.menu_open</td><td class="mono">bool</td><td>Открыто ли меню чита.</td></tr>
    <tr><td class="mono">api.menu_key()</td><td class="mono">str</td><td>Текущая клавиша меню.</td></tr>
    <tr><td class="mono">api.bhop(on=None)</td><td class="mono">bool</td><td>Без аргумента — состояние, с аргументом — вкл/выкл.</td></tr>
    <tr><td class="mono">api.snaptap(on=None)</td><td class="mono">bool</td><td>То же для snap-tap.</td></tr>
    <tr><td class="mono">api.autostop(on=None)</td><td class="mono">bool</td><td>То же для auto-stop.</td></tr>
    <tr><td class="mono">api.mode(name=None)</td><td class="mono">str/bool</td><td>superfast, fast, standard, slow.</td></tr>
    <tr><td class="mono">api.modes()</td><td class="mono">list</td><td>Список доступных режимов.</td></tr>
    <tr><td class="mono">api.pressed(key)</td><td class="mono">bool</td><td>Физически зажата клавиша (без наших нажатий).</td></tr>
    <tr><td class="mono">api.press(key, ms=30)</td><td class="mono">—</td><td>Нажать и отпустить через ms миллисекунд.</td></tr>
    <tr><td class="mono">api.hold(key) / api.release(key)</td><td class="mono">—</td><td>Зажать / отпустить вручную.</td></tr>
    <tr><td class="mono">api.nick / api.version</td><td class="mono">str</td><td>Ник из лоадера и версия билда.</td></tr>
  </table></div>
</div></section>

<section id="configs"><div class="wrap">
  <h2>Конфиги <em>.alcfg</em></h2>
  <p class="lead">Хранятся в configs/ в формате JSON. Пример структуры:</p>
  <div class="codebox"><div class="top"><span>configs/default.alcfg</span><button class="copy">copy</button></div>
<pre>{
  "version": "1.7",
  "bhop": true,
  "mode": "fast",
  "snaptap": false,
  "autostop": true,
  "autostop_cap_ms": 100,
  "menu_key": "insert",
  "nickname": "dan1il",
  "scripts": ["example.allua"]
}</pre></div>
  <div class="note">Список скриптов в конфиге — справочный: при загрузке конфига скрипты не стартуют автоматически, их запускаешь вручную.</div>
</div></section>

<section id="build"><div class="wrap">
  <h2>Сбор<em>ка</em></h2>
  <p class="lead">Что делает build.bat:</p>
  <ol class="steps">
    <li>Ставит <b>keyboard, psutil, pillow, pyinstaller</b>.</li>
    <li>Генерирует <b>logo.ico</b> из resources/al.png (если нет).</li>
    <li>Чистит build/, dist/, старый .spec.</li>
    <li>Собирает <b>onefile + noconsole</b>, зашивает resources/ внутрь.</li>
    <li>Кладёт внешние resources/, configs/, scripts/ рядом и пакует <b>dist/AntiLOSE.zip</b>.</li>
  </ol>
  <p class="lead">Результат: dist/AntiLOSE.zip — именно его публикуй в Releases.</p>
</div></section>

<section id="faq"><div class="wrap">
  <h2>FAQ / <em>troubleshooting</em></h2>
  <div class="tblwrap"><table>
    <tr><th>проблема</th><th>решение</th></tr>
    <tr><td>Меню не открывается на INSERT</td><td>CS2 должен быть в фокусе. Смотри статус в меню — там написано, почему фича на паузе.</td></tr>
    <tr><td>BHop / Snap-Tap / Auto-Stop не реагируют</td><td>Запусти AntiLOSE.exe от имени администратора — у CS2 могут быть права выше.</td></tr>
    <tr><td>SmartScreen блокирует exe</td><td>«Подробнее» → «Выполнить в любом случае».</td></tr>
    <tr><td>Антивирус удаляет exe</td><td>Добавь папку в исключения — PyInstaller-бинари часто дают ложные срабатывания.</td></tr>
    <tr><td>BHop пропускает прыжки в superfast</td><td>Это ограничение регистрации нажатий игрой; переключись на fast.</td></tr>
    <tr><td>resources/al.png не грузится</td><td>Положи al.png (256×256) в папку resources/ рядом с exe.</td></tr>
    <tr><td>Строка keys: в меню показывает «-»</td><td>Хук не ловит ввод — запусти от администратора.</td></tr>
  </table></div>
</div></section>

<section><div class="wrap">
  <h2>Disclaimer</h2>
  <p class="lead">Проект предоставляется исключительно в образовательных и исследовательских целях. Автор не несёт ответственности за неправомерное использование, блокировки аккаунтов или любой ущерб. Чит не читает и не пишет память игры, не хукает процесс и не взаимодействует с мышью — только генерирует клавиатурный ввод на уровне ОС.</p>
</div></section>

<footer><div class="wrap frow">
  <div>AntiLOSE © 2026 · movement external · by dan1il</div>
  <div class="flinks">
    <a href="https://github.com/Dan1il-code/antilose.cheat.dan1il.team.github.io" target="_blank">github</a>
    <a href="https://github.com/Dan1il-code/antilose.cheat.dan1il.team.github.io/releases" target="_blank">releases</a>
    <a href="https://t.me/antilose_tg" target="_blank">telegram</a>
    <a href="https://discord.gg/DFPu8rUNxr" target="_blank">discord</a>
  </div>
</div></footer>

<script>
document.querySelectorAll('.copy').forEach(function(b){
  b.addEventListener('click',function(){
    var pre=b.closest('.codebox').querySelector('pre');
    navigator.clipboard.writeText(pre.innerText).then(function(){
      b.textContent='copied';b.classList.add('ok');
      setTimeout(function(){b.textContent='copy';b.classList.remove('ok')},1400);
    });
  });
});
</script>
</body>
</html>
