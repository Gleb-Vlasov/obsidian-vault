---
tags:
  - moc
  - home
created: 2026-05-09
---

# 🏠 Home

> Central entry point. Each domain has its own map (MOC). Drop a file into the right folder — it appears in the corresponding MOC automatically.

---

## 🗺 Domains

| Domain | Map | Graph color |
| --- | --- | --- |
| 🌱 Personal | [[(MOC) Personal]] | 🟢 green |
| 💼 Work | [[(MOC) Work]] | 🔵 blue |
| 🎓 Study | [[(MOC) Study]] | 🟡 amber |
| 🚀 Projects | [[(MOC) Projects]] | 🟣 purple |
| 📚 Resources | [[(MOC) Resources]] | 🩵 teal |

---

## 🛠 System

- 📥 [[(MOC) Inbox]] — quick capture, sort later
- 📅 [[(MOC) Daily]] — daily notes
- 🧰 [[(MOC) System]] — templates, guides, Obsidian setup

---

## 🔥 Recent edits

```dataviewjs
const skip = ["_resources", "files", ".obsidian", ".trash"];
dv.table(
  ["File", "Folder", "Modified"],
  dv.pages('""')
    .where(p =>
      p.file.path !== dv.current().file.path &&
      !skip.some(s => p.file.path.startsWith(s))
    )
    .sort(p => p.file.mtime, "desc")
    .limit(15)
    .map(p => [p.file.link, p.file.folder, p.file.mtime])
);
```

---

_Made by Gleb Vlasov_
