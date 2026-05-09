# 📚 Obsidian Vault Template

A ready-to-use Obsidian vault template with automatic section maps (MOCs), frontmatter auto-fill, Excalidraw support, and a clean tag system. Download it, open in Obsidian, customize to your taste.

> The entry point inside the vault is `HOME.md`. This file documents how the vault is built and how to configure it.

---

## 🚀 Quick start

1. **Download** or clone the `obsidian-vault-en` folder.
2. **Open Obsidian** → `Open folder as vault` → pick `obsidian-vault-en`.
3. On first launch Obsidian will ask about **Restricted mode / Trust author** — click **Trust author and enable plugins**. Without this Dataview, Templater and Excalidraw will not start.
4. If something does not render — restart Obsidian once.
5. Open `HOME.md` — that's your dashboard.

---

## ✨ What this vault gives you

### 1. Automatic section maps (MOC)
Every root domain folder has its own `(MOC) Name.md` — a "section map". Inside the MOC sits a universal Dataview block that **gathers all files in its folder automatically** and groups them by subfolder. You never maintain lists by hand.

### 2. Auto-MOC for new folders
Create a new folder in the root (e.g. `60 Finance`) — `(MOC) Finance.md` is created **immediately**, no restart needed. This is powered by the `Auto MOC.md` startup script which on Obsidian load:
1. Catches up on existing root folders without a MOC.
2. Registers a `vault.on('rename')` listener that fires the moment you give a new folder its real name and drops a MOC inside.

If for some reason the listener didn't kick in — open `00 System/Templates/Auto MOC.md` and run `Ctrl+P` → `Templater: Replace templates in active file`.

> The numeric prefix (`10 `, `20 `, `60 `) is automatically stripped from the MOC name.

### 3. Frontmatter auto-fill
Create a file in any domain folder — Templater fills in `created`, `tags` (by domain) and `up` (link to the section MOC). No manual markup.

### 4. Excalidraw out of the box
The plugin is preinstalled and configured. Create drawings, schemas, mind-maps right inside Obsidian: `Ctrl+P` → `Excalidraw: Create new drawing`. Files go to `_resources/Excalidraw/`. The drawing template lives at `00 System/Templates/Excalidraw Template.excalidraw.md` — edit it to set your own defaults.

### 5. Two-layer tag system
- **Domain tag** (`#personal`, `#work`, `#study`, ...) — auto-set by folder. Don't think about it.
- **Cross-cutting tag** (`#project-X`, `#review-needed`, `#important`) — add manually when a topic crosses domains.

Full reference: `00 System/Tags.md`.

### 6. Knowledge graph with colored domains
The `up:` field in frontmatter creates a real graph link: HOME ← MOC ← notes. The graph looks star-shaped instead of a chaotic cloud.

In `Graph view` each domain is colored — you instantly see which area a node belongs to:

| Folder | Color |
|---|---|
| `00 System` | gray |
| `01 Inbox` | orange |
| `02 Daily` | teal |
| `10 Personal` | green |
| `20 Work` | blue |
| `30 Study` | amber |
| `40 Projects` | purple |
| `50 Resources` | teal-green |

Rules live in `.obsidian/graph.json` under `colorGroups` — each rule is `path:"folder name"` plus a color. You can edit them inside Obsidian: `Graph view → Groups → click the colored circle`. Changes save automatically.

**When you add a new domain**, also add a new color group: `Graph view → Groups → New group` → enter `path:"60 Finance"` → pick a color.

---

## 📁 Vault structure

```
obsidian-vault-en/
├── HOME.md                 ← navigation dashboard
├── README.md               ← this file
├── 00 System/              ← infrastructure
│   ├── (MOC) System.md
│   ├── Tags.md             ← tag reference
│   ├── Templates/          ← Templater templates
│   │   ├── Default Template.md
│   │   ├── Main Template.md
│   │   ├── Daily Template.md
│   │   ├── MOC Template.md
│   │   ├── Auto MOC.md     ← startup script for auto-MOC
│   │   └── Excalidraw Template.excalidraw.md
│   ├── Guides/
│   └── Obsidian/
├── 01 Inbox/               ← quick thought capture
├── 02 Daily/               ← daily notes
├── 10 Personal/            ← content domains (rename or delete freely)
├── 20 Work/
├── 30 Study/
├── 40 Projects/
├── 50 Resources/
├── _resources/
│   ├── images/             ← attachments (images, PDFs)
│   └── Excalidraw/         ← Excalidraw drawings
└── .obsidian/              ← settings and plugins (don't touch)
```

The numeric prefixes (`00`, `10`, `20`...) only control sorting in the side panel. `00` for system at the top, `10+` for content.

---

## 🧩 Installed plugins

| Plugin | Why |
|---|---|
| **Dataview** | Turns MOCs into live auto-lists. |
| **Templater** | Frontmatter auto-fill, auto-MOC. |
| **Excalidraw** | Drawings, diagrams, mind-maps. |

All three plugins are already downloaded and configured. After the first launch, confirm "trust author" — they'll auto-enable.

### Optional plugins worth adding
- **Spaced Repetition** — flashcards from notes (great for study domains).
- **Obsidian Git** — automatic backup to GitHub.
- **Calendar** — sidebar calendar for daily notes.

Install: `Settings (Ctrl+,)` → `Community plugins` → `Browse` → find → `Install` → `Enable`.

---

## 🛠 How to customize

### Rename a domain
1. Rename the folder inside Obsidian (right-click → Rename).
2. If you want the MOC renamed — rename it too, or just delete it. On next startup Auto MOC will regenerate it with the correct name.
3. Open `00 System/Tags.md` and update the tag table if the domain meaning changed.

### Add a new domain
1. Create a folder in root with a numeric prefix, e.g. `60 Finance`.
2. `(MOC) Finance.md` appears immediately — the listener is already registered. Done.
3. (Optional) To make Templater auto-add a domain tag for files created there — open `Settings → Templater → Folder Templates`, add a rule: `60 Finance` → `00 System/Templates/Default Template.md`. Then edit the template to add the new domain to `folderMap`.
4. (Optional) Add a color group in `Graph view → Groups → New group` for `path:"60 Finance"`.

### Remove a domain
Just delete the folder inside Obsidian. Nothing breaks.

### Change frontmatter shape
Edit the templates inside `00 System/Templates/`. Templater uses `<% ... %>` for dynamic values and `<%* ... -%>` for scripts.

---

## 📖 Daily workflows

### Create a note
Right-click target subfolder → `New note`. Frontmatter is filled in.

### Random thought, no idea where it belongs
Right-click `01 Inbox` → `New note`. Sort weekly into the right domain.

### Move a file from Inbox to a domain
Drag the file. **Update frontmatter manually** or run `Ctrl+P` → `Templater: Replace templates in active file`. Templater does not run on moves — only on creation.

### Create an Excalidraw drawing
`Ctrl+P` → `Excalidraw: Create new drawing`. The file goes to `_resources/Excalidraw/`. To embed it: `![[drawing name]]`.

### Find by topic
Type `#tag` in search or open `00 System/Tags.md` — it has live queries.

---

## 🔍 How a MOC works internally

Each MOC contains this block:

```
dataviewjs
const here = dv.current().file.folder;
const me = dv.current().file.path;
const pages = dv.pages(`"${here}"`).where(p => p.file.path !== me);
// ...group by subfolder
```

`dv.current().file.folder` is the path of the MOC's own folder. So no path is hardcoded. Rename the folder — the MOC keeps working. Move it — same. That's the main reason this stays stable.

---

## 🎯 Underlying principles

1. **Single source of truth** — structure is derived from file location + frontmatter. No manual lists.
2. **Folder answers "where"** — primary classification.
3. **Tag answers "about what"** — cross-cutting links between domains.
4. **MOC does not maintain lists by hand** — Dataview does it for you.
5. **Subfolders don't need their own MOC** — Dataview groups them as sections inside the parent MOC.
6. **Minimum frontmatter fields** — `created`, `tags`, `up`. Nothing more.

---

## 🧪 Weekly ritual (~15 min)

1. Sort `01 Inbox/` — for every note: move into a domain or delete.
2. Open `HOME.md`, glance at `Recent edits` — what mattered.
3. Search `#review-needed` and `#todo` — close what you can.

---

## 🚧 Don'ts

- ❌ Don't rename folders/files via the OS file explorer — only inside Obsidian, otherwise wikilinks break.
- ❌ Don't atomize notes Zettelkasten-style for the sake of it. A long coherent note is often better.
- ❌ Don't add MOCs to subfolders — Dataview groups them automatically.
- ❌ Don't proliferate tags. A cross-cutting tag is needed only when it actually crosses folder boundaries.
- ❌ Don't install plugins "just in case". Each plugin is a potential problem on update.

---

## ❓ Troubleshooting

**MOC shows nothing.**
Check Dataview is on: `Settings → Community plugins → Dataview` (toggle). Also make sure `Enable JavaScript Queries` is on inside Dataview — it's needed for `dataviewjs` blocks (already enabled in this vault by default).

**Templater doesn't fill frontmatter on note creation.**
Check `Settings → Templater → Trigger Templater on new file creation` — should be on. And `Folder Templates` should point to the right folders.

**Auto MOC doesn't create a MOC for a new folder.**
- Open `00 System/Templates/Auto MOC.md`, press `Ctrl+P` → `Templater: Replace templates in active file` — this re-registers the listener and catches up.
- Check `Settings → Templater → Startup Templates` — must contain `00 System/Templates/Auto MOC.md`. If empty — add it.
- If the folder is nested (not in root), no MOC is created — by design (Dataview will pick it up as a subsection inside the parent MOC).

**Excalidraw doesn't open a drawing.**
- Make sure the plugin is enabled: `Settings → Community plugins → Excalidraw`.
- If the drawing opens as plain markdown — press `Ctrl+P` → `Excalidraw: Toggle between Excalidraw and Markdown mode`.

**`up:` link broke after moving a file across domains.**
Open the file, fix `up: "[[(MOC) New domain]]"` manually, or run `Ctrl+P` → `Templater: Replace templates in active file`.

---

## 📝 License and distribution

Use this template however you want — for yourself, modify it, share it.

---

**The idea behind the system:** structure should work for you, not the other way around. Less manual markup, more automation, the graph grows on its own as you add notes.

---

_Made by Gleb Vlasov_
