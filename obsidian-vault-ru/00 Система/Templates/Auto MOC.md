<%*
// Стартовый скрипт Auto MOC:
// 1) При загрузке хранилища — сканирует корневые папки и создаёт (MOC) там, где его нет.
// 2) Регистрирует слушатели vault.on('create') и vault.on('rename'):
//    MOC создаётся сразу, как только пользователь дал папке реальное имя.
// 3) Чистит "пустые" MOC-заглушки, оставшиеся от папок-плейсхолдеров (Untitled и т.п.).
//
// Чтобы вручную перезапустить — открой этот файл и нажми
// Ctrl+P → "Templater: Replace templates in active file".

const vault = app.vault;

const skip = new Set([
  "00 Система",
  "01 Inbox",
  "02 Daily",
  "_resources",
  "files",
  "Templates",
  ".obsidian",
  ".trash",
  ".git",
  ".excalidraw",
]);

// Имена-плейсхолдеры, которые Obsidian даёт новой папке до переименования
const PLACEHOLDER_NAMES = new Set([
  "",
  "Untitled",
  "Без названия",
  "Без названия 1",
  "Untitled 1",
]);

const stripPrefix = (name) => name.replace(/^\d+\s+/, "").trim();

const isPlaceholder = (cleanName) => {
  if (!cleanName) return true;
  if (PLACEHOLDER_NAMES.has(cleanName)) return true;
  if (/^Untitled(\s+\d+)?$/i.test(cleanName)) return true;
  if (/^Без названия(\s+\d+)?$/i.test(cleanName)) return true;
  return false;
};

const mocBody = (title) => {
  const today = window.moment ? window.moment().format("YYYY-MM-DD") : new Date().toISOString().slice(0, 10);
  return `---
tags:
  - moc
created: ${today}
up: "[[HOME]]"
---

# ${title}

> Карта раздела. Файлы группируются автоматически по подпапкам. Возврат: [[HOME]]

---

\`\`\`dataviewjs
const here = dv.current().file.folder;
const me = dv.current().file.path;
const pages = dv.pages(\`"\${here}"\`).where(p => p.file.path !== me);

const groups = new Map();
for (const p of pages) {
  let rel = p.file.folder.substring(here.length).replace(/^\\//, "");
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
\`\`\`
`;
};

const isRootFolder = (item) => {
  if (!item || !item.children) return false;            // не папка
  if (item.path === "/" || item.path === "") return false;
  return !item.path.includes("/");                       // ровно один уровень от корня
};

// Удалить "пустые" MOC внутри папки (например "(MOC) .md" или "(MOC) Untitled.md")
const cleanupStaleMOCs = async (folder) => {
  if (!folder || !folder.children) return;
  for (const child of folder.children) {
    if (child.children) continue; // не файл
    if (!child.name.startsWith("(MOC) ")) continue;
    if (!child.name.endsWith(".md")) continue;
    const mocTitle = child.name.slice("(MOC) ".length, -".md".length).trim();
    if (isPlaceholder(mocTitle)) {
      try { await vault.delete(child); } catch (e) {}
    }
  }
};

const ensureMOC = async (folder) => {
  if (!folder || !folder.children) return;
  if (skip.has(folder.name) || folder.name.startsWith(".")) return;

  const cleanName = stripPrefix(folder.name);
  if (isPlaceholder(cleanName)) return; // ещё не дали имени — ждём rename

  await cleanupStaleMOCs(folder);

  const mocFileName = `(MOC) ${cleanName}.md`;
  const mocPath = `${folder.path}/${mocFileName}`;

  if (vault.getAbstractFileByPath(mocPath)) return;

  await vault.create(mocPath, mocBody(cleanName));
  new Notice(`Auto-MOC: создана карта «${cleanName}»`);
};

// ── 1. Стартовый скан: подчистить мусор и догнать пропущенные MOC
for (const child of vault.getRoot().children) {
  if (!isRootFolder(child)) continue;
  if (skip.has(child.name) || child.name.startsWith(".")) continue;
  await cleanupStaleMOCs(child);
  await ensureMOC(child);
}

// ── 2. Снимаем старые слушатели (если шаблон запускали повторно)
if (window.__autoMOCRefs) {
  for (const ref of window.__autoMOCRefs) {
    try { vault.offref(ref); } catch (e) {}
  }
}
window.__autoMOCRefs = [];

// ── 3. Слушатель rename — единственный триггер.
// На событие 'create' не реагируем, потому что Obsidian сначала создаёт папку
// с именем-плейсхолдером ("Без названия" / "Untitled"), а реальное имя
// устанавливает уже через rename.
window.__autoMOCRefs.push(vault.on("rename", (item, oldPath) => {
  if (!isRootFolder(item)) return;
  setTimeout(() => ensureMOC(item), 200);
}));

// ── 4. Слушатель create — только для редкого случая, когда папка создаётся
// сразу с финальным именем (например, через API/скрипт). Если имя плейсхолдер,
// ensureMOC внутри сам отфильтрует.
window.__autoMOCRefs.push(vault.on("create", (item) => {
  if (!isRootFolder(item)) return;
  // Большая задержка, чтобы Obsidian успел вызвать rename, если это
  // обычная "новая папка" из UI
  setTimeout(() => {
    const cleanName = stripPrefix(item.name);
    if (isPlaceholder(cleanName)) return;
    ensureMOC(item);
  }, 2000);
}));
-%>