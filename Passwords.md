# Passwords

A small password manager. Each entry is one file, encrypted with GnuPG. You have one master
password; GnuPG asks for it in its own window and remembers it for a while. AIcove never
sees it. Nobody can reset it: without it the entries can't be read.

**Using it**

- Click an entry to open it. **Copy** next to the password copies it, and so does a
  double-click on the entry. The clipboard is emptied again after 45 seconds.
- **New…**: name, user, password, address, notes, then Save. A `/` in the name makes a group,
  for example `server/database`.
- **Generate** makes a random password of 20 characters.
- **Lock** makes GnuPG forget the master password now.
- Every change is kept in the store's history, so an overwritten or deleted entry can be
  recovered.

**A second machine**

1. First machine: **More → Set sync address** (a git address you can push to), then **Sync now**.
2. First machine: **More → Export key**. Carry that file over yourself.
3. Second machine: **Get my store from another machine…**, then **More → Import key**. Delete
   the key file on both.

After that **Sync now** on either machine exchanges the changes. If the same entry was changed
on both before syncing, nothing is merged until you pick a side in the More menu.

The server only ever holds encrypted entries. The key is not put there.

---
*Made from the guide inside AIcove (`cove/data/guide.md`); it opens with the **?** button.*
