---
tags:
  - moc
  - resources
created: 2026-05-09
up: "[[HOME]]"
---

# 📚 Resources

> Section map. Files are grouped automatically by subfolder. Back to: [[HOME]]

---

```dataviewjs
const here = dv.current().file.folder;
const me = dv.current().file.path;
const pages = dv.pages(`"${here}"`).where(p => p.file.path !== me);

const groups = new Map();
for (const p of pages) {
  let rel = p.file.folder.substring(here.length).replace(/^\//, "");
  const top = rel === "" ? "📄 In section root" : rel.split("/")[0];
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
