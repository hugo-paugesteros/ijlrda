# Backups

As a lab member, you have access to (at least) two cloud platforms:

- [DropSU](https://dropsu.sorbonne-universite.fr/): managed by the university, 100 GB of storage
- [d'Alembert Nextcloud](https://nextcloud.dalembert.upmc.fr/): managed by the lab, 200 GB of storage

Both use the same software (Nextcloud), so this guide works with either of them (or both, if you want a double backup!).

## Before you start

Log in to [DropSU](https://dropsu.sorbonne-universite.fr/) or [d'Alembert Nextcloud](https://nextcloud.dalembert.upmc.fr/) and note these three values. Wherever you see them in this guide, replace them, including the braces, with your own.

| Variable | Where to find it |
|---|---|
| `{webdav_url}`{ style="white-space: nowrap" } | **Files** → **Files settings** (bottom left) → **WebDAV** |
| `{username}` | Shown when you create the app password (next line) |
| `{app_password}`{ style="white-space: nowrap" } | Your picture (top right) → **Settings** → **Security** → **Devices & sessions** → enter a name → **Create new app password**. Save it right away: it is only shown once |

!!! note "Why an app password?"
    Your main password also opens your other university or lab services. An app password only opens Nextcloud, and you can revoke it at any time. If you change your main password, the app password stays the same, so you don't have to reconfigure everything.

## Two kinds of backups

- A **mirror** (or *sync*) is an online copy of your files as they are now. Each sync replaces the previous copy.
- A **versioned backup** keeps a history: each backup adds a *snapshot* of your files, and you can go back to any snapshot you have kept.

| | Mirror | Versioned backup |
|---|---|---|
| Your computer is lost or broken | ✅ | ✅ |
| You deleted or damaged a file, and notice after the next sync or backup | ❌ the online copy is changed too | ✅ restore an older snapshot |
| You want last month's version of a file | ❌ | ✅ |
| Online storage needed | Same size as your files | Usually more, depending on how much your files change |
| Browse your files on the Nextcloud website | ✅ (rclone only) | ❌ you need the backup tool |
| Tool in this guide | Zotero file syncing, rclone | Kopia |

**Not sure which one to choose?** For your own work (thesis, code, data), prefer a versioned backup. A mirror is fine for files that rarely change or that you could get back another way.

## Backing up your Zotero library

Zotero mainly stores two things:

+ Metadata of each entry (authors, title, DOI, ...)
+ The files attached to these entries (your full-text PDFs, for instance)

With a free Zotero account, metadata is synced online without any storage limit, but attached files are limited to 300 MB. With a lot of PDFs, this fills up quickly.

Fortunately, Zotero can store the attached files somewhere else: the metadata stays on zotero.org, and the files go to DropSU or d'Alembert Nextcloud. You configure this once, and your library looks exactly the same.

In Zotero:

1. Go to **Edit** → **Settings** → **Account** (on macOS: **Zotero** → **Settings** → **Account**) and log in to your Zotero account if needed.
2. Under **File Syncing**, check **Sync attachment files in My Library using** and select **WebDAV**.
3. Fill in the fields that appear:

    | Field | Value |
    |---|---|
    | URL | select `https`, then paste `{webdav_url}` **without** the `https://` at the start |
    | Username | `{username}` |
    | Password | `{app_password}` |

    Zotero adds `/zotero/` at the end of the URL by itself.

4. Click **Verify Server**. If Zotero offers to create a `zotero` folder, accept. It should then say that file sync is successfully set up.

Zotero then syncs automatically. You can also force a sync with the button in the top-right corner.

## Backing up your files

Choose one of these options, depending on the [kind of backup](#two-kinds-of-backups) you want:

- **Kopia** for a versioned backup (recommended)
- **rclone** for a mirror

### First option: using Kopia

[Kopia](https://kopia.io/) takes regular *snapshots* of your folders, encrypts them and sends them to your cloud. We will use its graphical app, KopiaUI.

**1. Install it.** Download KopiaUI from the [releases page](https://github.com/kopia/kopia/releases/latest):

- Ubuntu: `kopia-ui_X.Y.Z_amd64.deb`
- Windows: `KopiaUI-Setup-X.Y.Z.exe`
- macOS: `KopiaUI-X.Y.Z.dmg`

**2. Create a folder for your backups.** On the Nextcloud website, create an empty folder named `kopia`. Kopia won't create it for you. Once Kopia uses it, never edit or delete anything inside: this could break your backups.

**3. Connect Kopia to your cloud** (only once). Open KopiaUI, choose **WebDAV Server** in the **Repository** tab, and fill in:

| Field | Value |
|---|---|
| WebDAV Server URL | `{webdav_url}/kopia` |
| Username | `{username}` |
| Password | `{app_password}` |

Kopia then asks you to choose a **repository password**, which encrypts your backups.

!!! danger "Don't lose the repository password"
    Without it, **nobody can recover your backups**, not even the IT team. Save it somewhere other than your computer, for example in an online password manager.

**4. Choose what to back up.** In the **Policies** tab, enter the full path of the folder to back up, for example `/home/jane/Documents/thesis`, and click **Set Policy**. Set a **Snapshot Frequency**, for example every hour, then click **Save Policy**.

To take a first snapshot right away, click **Snapshot Now** in the **Snapshots** tab.

!!! warning "Keep KopiaUI running"
    Automatic snapshots only happen while KopiaUI is open. Right-click its icon in the system tray and enable **Launch At Startup**.

**Ignore some files** (optional). Create a file named `.kopiaignore` in the folder you back up. It works like a `.gitignore`, and Kopia reads it automatically:

```
*.aux
.venv/
/data/raw/
```

**To get your files back**, open the **Snapshots** tab, click your folder, then the snapshot you want. You can download a single file by clicking it, or use **Restore** to recover everything. Restore into a new folder, to avoid overwriting your current files.

Try it once with one file, to make sure that it works.

!!! note "How far back can I go?"
    Kopia keeps many recent snapshots and fewer old ones, to save space. By default, you can go back to:

    | Period | What is kept |
    |---|---|
    | Last 2 days | one snapshot per hour |
    | Last week | one per day |
    | Last month | one per week |
    | Last 2 years | one per month |
    | Last 3 years | one per year |

    The 10 most recent snapshots are always kept too. Of course, Kopia can only keep snapshots it has taken: with one snapshot a day, you won't have one per hour.

    You can change these numbers in the **Policies** tab.

### Second option: using rclone

`rclone` copies a folder to your cloud, sending only what has changed. You set it up once, then run one command whenever you want to update the copy.

**1. Install it.** On Ubuntu, open a terminal and run:

```bash
sudo apt install rclone
```

For other systems, see the [installation page](https://rclone.org/install/).

**2. Connect it to your cloud** (only once):

```bash
rclone config create {name} webdav \
  url={webdav_url} \
  vendor=nextcloud \
  user={username} \
  pass={app_password} \
  --obscure
```

On Windows, write it on a single line, without the `\`.

Replace `{name}` with any name you like for this connection, without spaces (e.g. `dalembert`). Use the same name in the commands below.

Check that it works. This should list your online folders:

```bash
rclone lsd {name}:
```

**3. Back up your folder.** Replace `{folder}` with the full path of the folder to back up, for example `/home/jane/Documents/thesis`:

```bash
rclone sync "{folder}" {name}:backup -P
```

Your files are now in the `backup` folder of your cloud. Run this command again whenever you want to update them.

!!! warning "Use a dedicated folder"
    Keep the `backup` folder for rclone only: anything in it that is not in `{folder}` will be deleted. To back up several folders, give each one its own name, such as `{name}:backup-data`.

**Ignore some files** (optional). Like git with `.gitignore`, rclone can skip files you don't need to back up. Create a file named `.rcloneignore` in `{folder}`, with one pattern per line:

```
# LaTeX temporary files
*.aux
*.log

# Python environments, wherever they are
.venv/
__pycache__/

# Only the data/raw folder at the root of {folder}
/data/raw/
```

Then add `--exclude-from` to your command:

```bash
rclone sync "{folder}" {name}:backup -P --exclude-from "{folder}/.rcloneignore"
```

!!! warning "Not exactly a `.gitignore`"
    - Folders **must** end with `/`: `build/` ignores the folder, `build` does not.
    - Exceptions starting with `!` don't work.
    - rclone doesn't read this file by itself, so don't forget `--exclude-from`.

    Add `--dry-run` to the command to check what would be copied, without changing anything.

**To get your files back**, download the `backup` folder from the Nextcloud website.

## References

This guide only covers the basics. To go further, see the official documentation:

- **Nextcloud**: [accessing your files using WebDAV](https://docs.nextcloud.com/server/latest/user_manual/en/files/access_webdav.html), including from your file manager on Linux, macOS and Windows
- **Zotero**: [data and file syncing](https://www.zotero.org/support/sync)
- **Kopia**: [getting started](https://kopia.io/docs/getting-started/), [ignoring files](https://kopia.io/docs/advanced/kopiaignore/) and [full documentation](https://kopia.io/docs/)
- **rclone**: [WebDAV setup](https://rclone.org/webdav/), [ignoring files](https://rclone.org/filtering/) and [full documentation](https://rclone.org/docs/)
