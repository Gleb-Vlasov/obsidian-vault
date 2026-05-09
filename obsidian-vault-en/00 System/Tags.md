---
created: 2026-05-09
tags:
  - system
  - moc
up: "[[(MOC) System]]"
---

# 🏷 Tags Guide

> Folders answer "where does this go". Tags answer "what's it about". If you want to add a new cross-cutting tag — list it here and use it.

---

## 🔵 Domain tags (auto-set by Templater)

| Tag | Domain |
|---|---|
| `#personal` | 🌱 Personal |
| `#work` | 💼 Work |
| `#study` | 🎓 Study |
| `#projects` | 🚀 Projects |
| `#resources` | 📚 Resources |
| `#system` | System files |
| `#inbox` | Inbox |
| `#daily` | Daily notes |

These duplicate the folder, but help with graph filters and Dataview queries.

---

## 🟢 Cross-cutting tags — by topic

Link files across domains. Examples:

| Tag | When to apply |
|---|---|
| `#project-X` | All files for project X. |
| `#tool-X` | Notes about a specific tool. |

---

## 🟡 Cross-cutting tags — status and process

| Tag | When to apply |
|---|---|
| `#fleeting` | Rough thought, needs refining. |
| `#review-needed` | Needs revisiting. |
| `#important` | Fast-find marker. |
| `#todo` | Contains action items. |
| `#archive` | Outdated but kept. |

---

## 📊 Live queries

### Needs work
```dataview
LIST
FROM #review-needed OR #todo
SORT file.mtime DESC
```

### Inbox to sort
```dataview
LIST
FROM #fleeting
SORT file.mtime DESC
```

---

## 💡 Principles

1. **Domain tag is automatic** — don't think about it.
2. **Add cross-cutting tag only when it crosses folder boundaries.**
3. **Don't proliferate tags.** Excess tags pollute the graph.
4. **Remove status tags once resolved.**
