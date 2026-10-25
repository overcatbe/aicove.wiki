# Where things are

Everything is a plain text file and can be edited by hand.

| What | Where |
|---|---|
| Settings of this machine | `~/.config/aicove/config.toml` |
| Launchers | `~/.config/aicove/launchers/` |
| Your AIcove folder: personas (each a folder with persona.txt, picture, knowledge, notes), agents and their reports, writing projects, documents, work | `~/AIcove/` |
| Tools | `~/.config/aicove/tools/` |
| Passwords | `~/.password-store/` |
| Logs, downloads in progress, old versions of saved launchers and tools | `~/.cache/aicove/` |
| What the AIs did with files; old versions of files they changed | `~/.cache/aicove/access.log`, `~/.cache/aicove/access-backups/` |
| The program | the folder you cloned; `git pull` there updates it |

To take everything that is yours to another machine, copy `~/AIcove/`. Launchers and tools
belong to one machine, because the model files and programs differ. A persona names the
launchers it runs on (`models:` in its file); on a machine without them, pick another.

**Documents and work.** `~/AIcove/documents/` is for material every persona with file access
may read; `~/AIcove/work/` is where they may write (each change after your OK). Both are
ordinary entries of the file access settings and can be changed there.

---
*Made from the guide inside AIcove (`cove/data/guide.md`); it opens with the **?** button.*
