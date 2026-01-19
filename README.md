# 🗂️ Steam Shark – Data Repository

This repository contains structured data used by the [Steam Shark](https://steamshark.fborges.dev/) browser extension — a security tool designed to protect Steam users from phishing attacks and scams.

> Quick note: All information is updated daily. Steamshark uses an SQLite databse to have faster response times.

---

## 📁 Contents

```
├── websites/
│ ├── scam_websites.json
│ ├── trusted_websites.json
│ └── occurrences.json
├── users/
│ └── occurrences.json
│ └── users.json
├── README.md
```

- `websites`

  - `trusted_websites.json`  
    A curated list of trusted Steam-related websites used to validate safe links in messages, chats, and pages.

  - `scam_websites.json`  
    A curated list of scam Steam-related websites.

  - `occurrences.json`  
    A log of URL interaction events grouped by website ID.

- `users`

  - `users.json`  
    A curated list of steam users repulitation.


  - `occurrences.json`  
    A log of user interaction events grouped by user ID.

---

## 📄 File Descriptions

### X `scamd_websites.json`

```json
{
  "id": "scamwebsite",
  "url": "https://scamwebsite.scamwebsite",
  "description": "Fraudulent phising website!",
  "occurrences": ["occurrence_id1", "occurrence_id2"]
}
```

### ✅ `trusted_websites.json`

```json
{
  "id": "steamdb",
  "url": "https://steamdb.info/",
  "description": "Database of everything on Steam!",
  "occurrences": ["occurrence_id3", "occurrence_id4"]
}
```
