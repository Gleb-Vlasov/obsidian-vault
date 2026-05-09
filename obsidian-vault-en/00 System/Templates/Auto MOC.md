<%*
// Auto MOC startup script:
// 1) On vault load — scans root folders and creates (MOC) where missing.
// 2) Registers vault.on('rename') listener: a MOC is created the moment the user
//    gives a new folder a real name (Obsidian first creates a folder with a
//    placeholder name like "Untitled", so we cannot react on 'create').
// 3) Cleans up stale (MOC) Untitled.md leftovers from placeholder folders.
//
// To re-run manually — open this file and press
// Ctrl+P → "Templater: Replace templates in active file".

const vault = app.vault;

const skip = new Set([
  "00 System",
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

const PLACEHOLDER_NAMES = new Set([
  "",
  "Untitled",
  "Untitled 1",
  "New folder",
]);

const stripPrefix = (name) => name.replace(/^\d+\s+/, "").trim();

const isPlaceholder = (cleanName) => {
  if (!cleanName) return true;
  if (PLACEHOLDER_NAMES.has(cleanName)) return true;
  if (/^Untitled(\s+\d+)?$/i.test(cleanName)) return true;
  if (/^New folder(\s+\d+)?$/i.test(cleanName)) return true;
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

> Section map. Files are grouped automatically by subfolder. Back to: [[HOME]]

---

\`\`\`dataviewjs
const here = dv.current().file.folder;
const me = dv.current().file.path;
const pages = dv.pages(\`"\${here}"\`).where(p => p.file.path !== me);

const groups = new Map();
for (const p of pages) {
  let rel = p.file.folder.substring(here.length).replace(/^\\//, "");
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
\`\`\`
`;
};

const isRootFolder = (item) => {
  if (!item || !item.children) return false;
  if (item.path === "/" || item.path === "") return false;
  return !item.path.includes("/");
};

const cleanupStaleMOCs = async (folder) => {
  if (!folder || !folder.children) return;
  for (const child of folder.children) {
    if (child.children) continue;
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
  if (isPlaceholder(cleanName)) return;

  await cleanupStaleMOCs(folder);

  const mocFileName = `(MOC) ${cleanName}.md`;
  const mocPath = `${folder.path}/${mocFileName}`;

  if (vault.getAbstractFileByPath(mocPath)) return;

  await vault.create(mocPath, mocBody(cleanName));
  new Notice(`Auto-MOC: created map "${cleanName}"`);
};

// 1. Startup scan: clean leftovers and catch up on missing MOCs
for (const child of vault.getRoot().children) {
  if (!isRootFolder(child)) continue;
  if (skip.has(child.name) || child.name.startsWith(".")) continue;
  await cleanupStaleMOCs(child);
  await ensureMOC(child);
}

// 2. Remove old listeners (in case the template is re-run)
if (window.__autoMOCRefs) {
  for (const ref of window.__autoMOCRefs) {
    try { vault.offref(ref); } catch (e) {}
  }
}
window.__autoMOCRefs = [];

// 3. Rename listener — main trigger.
window.__autoMOCRefs.push(vault.on("rename", (item, oldPath) => {
  if (!isRootFolder(item)) return;
  setTimeout(() => ensureMOC(item), 200);
}));

// 4. Create listener — only fires when a folder appears with its final name
//    (e.g. via API/script). For UI-created folders, the placeholder filter
//    inside ensureMOC will short-circuit until rename happens.
window.__autoMOCRefs.push(vault.on("create", (item) => {
  if (!isRootFolder(item)) return;
  setTimeout(() => {
    const cleanName = stripPrefix(item.name);
    if (isPlaceholder(cleanName)) return;
    ensureMOC(item);
  }, 2000);
}));
-%>