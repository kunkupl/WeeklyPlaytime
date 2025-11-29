# WeeklyPlaytime

A lightweight and stable **weekly playtime tracking plugin** for  
**SCP: Secret Laboratory (EXILED)**.

This plugin records how long each player stays on the server and stores the data in  
a simple `playtime.csv` file.

Supports **UTF-8 nicknames**, automatic saving, nickname updates,  
and safe file replacement during runtime.

---

## ✨ Features

- ✔ Tracks every player's **total playtime** based on `UserId`
- ✔ Saves data in `EXILED/Configs/WeeklyPlaytime/playtime.csv`
- ✔ Automatically updates:
  - When the player is verified (joins)
  - When the player disconnects
  - When a round ends
- ✔ Nickname updates do *not* reset playtime
- ✔ Uses CSV with UTF-8 encoding (supports Chinese names)
- ✔ Safe file replacement logic (prevents data loss on save)
- ✔ Handles concurrent read/write gracefully
- ✔ Extremely stable (optimized version by 秋风拂过发梢)

---

## 📁 File Format

The saved CSV looks like:

