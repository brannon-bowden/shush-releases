# Launchers and shush:// links

Shush answers `shush://` links. Open one from Raycast, Alfred, a Shortcut,
a wiki page or a terminal (`open "shush://connect/web-1"` on a Mac,
`start shush://connect/web-1` on Windows), and Shush comes forward and does
what the link says.

- [Raycast](#raycast) · [Alfred](#alfred) · [Shortcuts](#shortcuts)
- [The links](#the-links) · [What a link can and can't do](#what-a-link-can-and-cant-do)
- [launcher.json](#launcherjson)

## Raycast

Three commands: **Connect to Host**, **Open Workspace** and **Run Snippet**.
In Connect, ⌘↩ opens a new tab and ⌥↩ opens Files. The extension isn't in
the Raycast Store yet; install it in developer mode:

```sh
cd integrations/raycast
npm install
npm run dev
```

See [integrations/raycast/README.md](../integrations/raycast/README.md).

## Alfred

One keyword, `shush`, for hosts, workspaces and snippets. Build the
workflow and open it to import (needs the Powerpack):

```sh
integrations/alfred/build.sh
open integrations/alfred/build/Shush.alfredworkflow
```

See [integrations/alfred/README.md](../integrations/alfred/README.md).

## Shortcuts

Use the **Open URLs** action with a link:

1. In Shortcuts, make a new shortcut and add **Open URLs**.
2. Type the link, for example `shush://open/acme-production` or
   `shush://connect/harbor-hotel-web?tab=new`.
3. Run it, add it to the menu bar, or give it a keyboard shortcut.

To get a link that keeps working after a rename, right-click the host,
workspace or snippet in Shush and choose **Copy Link**: it names the record
by id.

Shush has no App Intents (Shortcuts actions of its own) yet. They would mean
a second, Swift-only way to list hosts, built into the Xcode project, with
no tests on CI, and Open URLs already does the job. They may come later.

## The links

```
shush://connect/<host>[?tab=new][&files=1]
shush://serial/<device>[?tab=new]
shush://open/<workspace>
shush://tunnel/<tunnel>/start
shush://tunnel/<tunnel>/stop
shush://snippet/<snippet>[?host=<host>][&var.<name>=<value>…]
shush://palette[?q=<text>]
```

**Names.** `<host>` and the others are an id (what Copy Link gives), or a
name in any case, percent-encoded: `shush://connect/Harbor%20Hotel%20Web`.
A name's *slug* works too: lowercase, with anything but letters and digits
turned into `-`, so `shush://connect/harbor-hotel-web`. A serial device also
answers to its port (`COM3`). Ids win over names, and names over slugs.

**connect** does what ↩ does in the palette: it goes back to the host's open
tab, or opens one. `tab=new` always opens a new tab. `files=1` opens Files
(SSH hosts; a Telnet host connects and says Files needs SSH). If a name
matches more than one host, the palette opens with that text so you can pick.

**snippet** opens the run sheet with `host` picked and each `var.<name>`
filled in: `shush://snippet/disk-usage?host=web-1&var.path=/var`. Variables
the link leaves out start as they do when you run the snippet yourself; a
variable the snippet doesn't have is dropped, with a note.

**palette** opens the palette, searching for `q`.

**tunnel** starts or stops a tunnel. Starting one that's running (or
stopping one that isn't) just says so.

Links are strict, so a typo shows a message instead of doing something
close: an unknown action or option, a repeated option, a bad value
(`tab=old`), a user, password or port, or more than 2048 characters.

## What a link can and can't do

Any web page can open a `shush://` link, so Shush treats every link as
untrusted.

- **Straight away**, because each is one click in Shush: connecting,
  opening the palette, starting or stopping a tunnel, and opening a
  workspace. Connecting still asks for passwords and new host keys as usual.
- **Only after you confirm in Shush:**
  - **Snippets never run from a link.** The run sheet opens filled in, with
    "Opened from a link. Check the command before you run it." Nothing runs
    until you press Run, and a command that looks destructive (`rm -rf`,
    `shutdown`…) asks again, even for one host.
  - **A workspace whose tabs type commands** asks first and lists them.
- **Never:** a link can't edit, delete, import, export, change settings or
  show anything secret.
- **One at a time.** Links wait while a sheet is open. Four can wait; more
  are dropped, with a message.

Anything Shush can't follow (an unknown name, a bad link) shows a short
message in the window and does nothing else.

### Where the scheme is registered

- **macOS:** in Shush's Info.plist. macOS picks it up when Shush.app is
  first opened or copied to Applications.
- **Windows:** the installer adds `HKCU\Software\Classes\shush` (or
  `HKLM` for an all-users install) and removes it on uninstall. A link opened
  while Shush runs goes to the running Shush; only one runs at a time.

## launcher.json

Raycast and Alfred list what Shush writes to `launcher.json`, next to its
library:

- macOS: `~/Library/Application Support/sySSH/launcher.json`
- Windows: `%APPDATA%\Shush\launcher.json`

Shush rewrites it a second after the library changes (your edits, sync,
imports), only when something in it changed, readable only by you.
**Settings › General › Launchers › Share host names with launchers** turns
it off; off deletes the file. The same section shows the path and copies it.

```json
{
  "version": 1,
  "app": "Shush",
  "hosts": [
    {"id": "3f0c…", "name": "Harbor Hotel Web", "group": "Harbor Hotel › Web", "kind": "ssh", "url": "shush://connect/3f0c…"}
  ],
  "workspaces": [{"id": "9a1e…", "name": "Acme production", "url": "shush://open/9a1e…"}],
  "snippets": [{"id": "c7d2…", "name": "Disk usage", "group": "Acme", "url": "shush://snippet/c7d2…"}]
}
```

| Field | Why it's there |
| --- | --- |
| `version` | So a launcher can refuse a format it doesn't know. |
| `app` | So a reader knows it found the right file. |
| `id` | The stable part of a link: it survives renames. |
| `name` | What the launcher shows and searches. |
| `group` | The group path, shown and searched ("acme" finds Acme's hosts). For a snippet, the group it's for. Left out when there's none. |
| `kind` | `ssh`, `telnet` or `serial`, for the icon and the actions offered. |
| `url` | The link, for scripts that just open it. Raycast and Alfred build theirs from `id`. |

Nothing else is in it: no addresses, ports, users, keys, notes, snippet
commands or tunnels.
