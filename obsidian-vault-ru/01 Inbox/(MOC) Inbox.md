---
tags:
  - moc
  - inbox
created: 2026-05-09
up: "[[HOME]]"
---

# 📥 Inbox

> Сюда складываешь всё, что пришло в голову, но пока непонятно куда деть. Раз в неделю разбираешь — переносишь в нужный домен. Возврат: [[HOME]]

---

```dataviewjs
const here = dv.current().file.folder;
const me = dv.current().file.path;
const pages = dv.pages(`"${here}"`).where(p => p.file.path !== me);

const groups = new Map();
for (const p of pages) {
  let rel = p.file.folder.substring(here.length).replace(/^\//, "");
  const top = rel === "" ? "📄 В корне раздела" : rel.split("/")[0];
  if (!groups.has(top)) groups.set(top, []);
  groups.get(top).push(p);
}

for (const [name, items] of [...groups.entries()].sort()) {
  dv.header(2, name);
  dv.list(
    items.sort((a, b) => a.file.name.localeCompare(b.file.name))
         .map(p => p.file.link)
  );
}
```
