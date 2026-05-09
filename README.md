<h1 align="center">📚 Obsidian Vault Template</h1>

<p align="center">
  <b>A plug-and-play Obsidian vault that organizes itself.</b><br/>
  <i>Готовое хранилище для Obsidian, которое организует себя само.</i>
</p>

<p align="center">
  <a href="#-english"><img src="https://img.shields.io/badge/Read_in-English-2196F3?style=for-the-badge" alt="English"/></a>
  &nbsp;
  <a href="#-русский"><img src="https://img.shields.io/badge/Читать_на-Русском-D52B1E?style=for-the-badge" alt="Русский"/></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Obsidian-1.5+-7C3AED?logo=obsidian&logoColor=white" alt="Obsidian"/>
  <img src="https://img.shields.io/badge/Dataview-included-4CAF50" alt="Dataview"/>
  <img src="https://img.shields.io/badge/Templater-included-FF9800" alt="Templater"/>
  <img src="https://img.shields.io/badge/Excalidraw-included-9C27B0" alt="Excalidraw"/>
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT"/>
</p>

---

## 🇺🇸 English

### Stop fighting your notes app. Start writing.

You opened Obsidian, stared at the empty sidebar, watched a few YouTube tutorials, built a folder structure you'll regret in two weeks, and abandoned the vault three notes later. We've all been there.

**This vault is the system you wish you'd had on day one.** Drop a file into any folder — frontmatter is filled in, tags are set, the section map updates itself, and the file shows up in the right corner of your knowledge graph. No manual lists. No upkeep. Just write.

### ✨ What makes it different

🗺 **Self-updating Maps of Content (MOCs)** — every domain folder has a Dataview-powered map that lists everything inside, grouped by subfolder. You never maintain it. Rename folders, move files, restructure freely — it keeps working.

⚡ **Auto-MOC on folder creation** — create a new folder in the root, name it, and a properly titled MOC appears in it **immediately**. No restart, no manual setup. Powered by a Templater startup script that listens to vault events.

📝 **Frontmatter that fills itself** — `created`, `tags`, `up:` — all populated by Templater the moment you create a file. You think about content; the metadata thinks about itself.

🎨 **A graph that actually means something** — every domain has its own color in the graph view. Personal notes glow green, work notes are blue, study amber, projects purple. You see the shape of your mind at a glance.

✏️ **Excalidraw out of the box** — preinstalled, preconfigured, with a dedicated drawings folder and a custom template. Sketch a diagram in two clicks.

🏷 **Two-layer tag system that doesn't explode** — domain tags (auto) tell you "where", cross-cutting tags (manual) tell you "about what". Used right, they replace ten plugins.

🌐 **A star-shaped knowledge graph by design** — the `up:` field creates real graph links from notes to MOCs to HOME. No more chaotic hairballs.

### 🚀 Get started in 60 seconds

```bash
git clone https://github.com/Gleb-Vlasov/obsidian-vault.git
```

1. Open Obsidian → `Open folder as vault` → pick `obsidian-vault-en/`.
2. On first launch click **Trust author and enable plugins** when Obsidian asks.
3. Open `HOME.md`. You're done.

### 🧩 Bundled plugins

| Plugin | What it does |
|---|---|
| [Dataview](https://github.com/blacksmithgu/obsidian-dataview) | Turns MOCs into live auto-lists. |
| [Templater](https://github.com/SilentVoid13/Templater) | Frontmatter automation, auto-MOC. |
| [Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin) | Drawings, diagrams, mind-maps. |

All three are pre-downloaded into `.obsidian/plugins/` and configured. No extra steps.

### 📦 Two versions, identical features

| Folder | Language | Read more |
|---|---|---|
| [`obsidian-vault-en/`](./obsidian-vault-en/) | 🇺🇸 English | [Full guide →](./obsidian-vault-en/README.md) |
| [`obsidian-vault-ru/`](./obsidian-vault-ru/) | 🇷🇺 Russian | [Полное руководство →](./obsidian-vault-ru/README.md) |

The mechanics — Dataview queries, Templater scripts, graph color rules — are identical. Folder names, MOC titles, templates and tag guides are translated.

### 💡 Who this is for

- You're new to Obsidian and don't want to spend your first month yak-shaving folder structures.
- You're a long-time Obsidian user whose vault has become a junk drawer and you want a clean reset.
- You like systems that work *with* you, not ones that demand discipline before they pay off.

### 📝 License

MIT — feel free to use this template for your own knowledge base. See [LICENSE](./LICENSE).

---

## 🇷🇺 Русский

### Хватит бороться с заметками. Просто пиши.

Ты открыл Obsidian, посмотрел на пустую боковую панель, пересмотрел пару гайдов на YouTube, выстроил структуру папок, о которой через две недели пожалеешь, и забросил хранилище после трёх заметок. Все там были.

**Это хранилище — та система, которую хочется иметь с первого дня.** Кидаешь файл в любую папку — frontmatter заполняется, теги ставятся, карта раздела обновляется, файл встаёт в нужный угол графа знаний. Никаких ручных списков. Никакой рутины. Просто пиши.

### ✨ Чем оно отличается

🗺 **Самообновляющиеся карты разделов (MOC)** — у каждой доменной папки своя карта на Dataview: показывает всё внутри, группируя по подпапкам. Поддерживать руками не надо. Переименовывай папки, двигай файлы, перестраивай — всё продолжает работать.

⚡ **Автогенерация MOC при создании папки** — создаёшь новую папку в корне, даёшь имя — `(MOC) Имя.md` появляется **сразу**. Без перезапуска, без ручной настройки. Стартовый скрипт Templater слушает события vault и реагирует мгновенно.

📝 **Frontmatter, который заполняется сам** — `created`, `tags`, `up:` Templater подставляет в момент создания файла. Ты думаешь о содержании, метаданные думают о себе сами.

🎨 **Граф знаний, который что-то значит** — у каждого домена свой цвет. Личные заметки зелёные, рабочие синие, учебные янтарные, проекты фиолетовые. Видишь форму своего мышления одним взглядом.

✏️ **Excalidraw из коробки** — установлен, настроен, со своей папкой для рисунков и шаблоном. Нарисовать схему — два клика.

🏷 **Двухслойная система тегов, которая не разрастается в хаос** — доменные теги (авто) отвечают «где», поперечные (вручную) — «о чём». При правильном использовании заменяют десяток плагинов.

🌐 **Звёздный граф знаний по дизайну** — поле `up:` создаёт реальные графовые связи: HOME ← MOC ← заметки. Никаких хаотичных клубков.

### 🚀 Начать за 60 секунд

```bash
git clone https://github.com/Gleb-Vlasov/obsidian-vault.git
```

1. Открой Obsidian → `Open folder as vault` → выбери `obsidian-vault-ru/`.
2. На первом запуске нажми **Trust author and enable plugins**, когда Obsidian спросит.
3. Открой `HOME.md`. Готово.

### 🧩 Встроенные плагины

| Плагин | Что делает |
|---|---|
| [Dataview](https://github.com/blacksmithgu/obsidian-dataview) | Превращает MOC в живые автосписки. |
| [Templater](https://github.com/SilentVoid13/Templater) | Автозаполнение frontmatter, автогенерация MOC. |
| [Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin) | Рисунки, диаграммы, mind-map. |

Все три уже скачаны в `.obsidian/plugins/` и настроены. Без лишних шагов.

### 📦 Две версии, одинаковые возможности

| Папка | Язык | Подробнее |
|---|---|---|
| [`obsidian-vault-ru/`](./obsidian-vault-ru/) | 🇷🇺 Русский | [Полное руководство →](./obsidian-vault-ru/README.md) |
| [`obsidian-vault-en/`](./obsidian-vault-en/) | 🇺🇸 English | [Full guide →](./obsidian-vault-en/README.md) |

Механика — Dataview-запросы, Templater-скрипты, правила цветов графа — одинакова. Различаются только названия папок, заголовки MOC, тексты шаблонов и справочника тегов.

### 💡 Кому это подойдёт

- Ты новичок в Obsidian и не хочешь тратить первый месяц на полировку структуры папок вместо того, чтобы писать.
- Ты опытный пользователь, чьё хранилище превратилось в свалку, и хочется чистого старта.
- Тебе нравятся системы, которые работают *с тобой*, а не требуют дисциплины ещё до того, как начнут приносить пользу.

### 📝 Лицензия

MIT — используй этот шаблон для своей базы знаний без ограничений. См. [LICENSE](./LICENSE).

---

<p align="center">
  <i>Made with care by <b>Gleb Vlasov</b></i><br/>
  ⭐ <b>If this vault saved you a weekend, consider starring the repo.</b>
</p>
