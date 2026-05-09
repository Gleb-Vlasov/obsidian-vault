<%*
const folderMap = {
  "10 Personal": { moc: "(MOC) Personal", tag: "personal" },
  "20 Work": { moc: "(MOC) Work", tag: "work" },
  "30 Study": { moc: "(MOC) Study", tag: "study" },
  "40 Projects": { moc: "(MOC) Projects", tag: "projects" },
  "50 Resources": { moc: "(MOC) Resources", tag: "resources" },
  "00 System": { moc: "(MOC) System", tag: "system" },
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

