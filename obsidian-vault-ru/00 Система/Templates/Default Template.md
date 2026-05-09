<%*
const folderMap = {
  "10 Личное": { moc: "(MOC) Личное", tag: "personal" },
  "20 Работа": { moc: "(MOC) Работа", tag: "work" },
  "30 Учёба": { moc: "(MOC) Учёба", tag: "study" },
  "40 Проекты": { moc: "(MOC) Проекты", tag: "projects" },
  "50 Ресурсы": { moc: "(MOC) Ресурсы", tag: "resources" },
  "00 Система": { moc: "(MOC) Система", tag: "system" },
  "01 Inbox": { moc: "(MOC) Inbox", tag: "inbox" },
  "02 Daily": { moc: "(MOC) Daily", tag: "daily" },
};
const folder = tp.file.folder(true) || "";
const top = folder.split("/")[0];
const info = folderMap[top] || { moc: "", tag: "" };
-%>
---
created: <% tp.date.now("YYYY-MM-DD") %>
tags:
  - <% info.tag %>
up: "[[<% info.moc %>]]"
---

