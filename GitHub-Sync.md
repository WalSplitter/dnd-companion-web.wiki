A group that keeps its vault in a GitHub repository can use it straight from there: on any device, phones and tablets included, in any browser. Every player opens it in their browser and saves their changes back as commits under their own account.

```mermaid
flowchart LR
  A["✏️ Edit on the sheet"] --> B["📥 Collected in the browser"]
  B -->|"5 min after the last edit,<br>leaving the page or a click"| C["📦 One commit"]
  C --> D[("GitHub repository")]
  D -->|"next load"| E["👥 Everyone else"]
```

## Folder or GitHub?

| | 📁 From a folder | ☁️ From GitHub |
| --- | --- | --- |
| **Where the vault is** | a folder on your device | a GitHub repository |
| **Devices** | desktop | any, phones and tablets included |
| **Saving changes** | straight into the files (Chrome, Edge) | as commits under your account (any browser) |
| **Works in [[Owlbear Rodeo]]** | no | yes |
| **You need** | nothing | a GitHub account and an access token |

## For the repository owner (usually the DM)

1. **Put the vault in a GitHub repository.** Public or private. A *public* repository can be read by anyone, with or without the app.
2. **Add every player who should save changes as a collaborator:** **Settings → Collaborators → Add people**, with write access. Players who only *read* a public repository need no access.
3. **Let the app commit to the branch.** It pushes straight to the branch, not through pull requests. Keep rules that require pull requests or reviews off that branch, or give the players their own branch.

> [!TIP]
> **Move the repository into a GitHub organization** (free). GitHub does not let fine-grained tokens *write* to a repository in someone else's personal account. In an organization, players can use a fine-grained token limited to just this repository. Under the organization's **Settings → Personal access tokens**, allow fine-grained tokens, and approve the players' tokens if approval is required.

## For each player: create an access token

Every player creates **their own** token. Commits then show who changed what, and a token can be revoked without locking anyone else out. **Never share a token.**

| The repository is in … | To read only | To read and save |
| --- | --- | --- |
| your own account or an organization you belong to | fine-grained, **Contents: Read-only** | fine-grained, **Contents: Read and write** |
| someone else's personal account (you are a collaborator) | public: any token; private: classic, `repo` | classic, `public_repo` (public) or `repo` (private) |

### Fine-grained token (recommended)

GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token** ([direct link](https://github.com/settings/personal-access-tokens/new)):

- **Resource owner:** the account or organization that owns the vault repository.
- **Expiration:** a date, e.g. the end of the campaign season.
- **Repository access:** **Only select repositories** → the vault repository.
- **Permissions → Add permissions → Contents:** **Read and write** (or **Read-only**). GitHub adds **Metadata: Read-only** by itself. Nothing else is needed.

### Classic token (repository in someone else's personal account)

Same place, **Tokens (classic) → Generate new token (classic)**. Tick only `public_repo` (public repository) or `repo` (private) and set an expiration.

> [!WARNING]
> A classic token can push to *every* repository you have write access to, your own included. Keep its expiry short and use it only for this app.

> [!NOTE]
> Why a token even for a public repository? Without one, GitHub allows only 60 requests an hour, and loading a vault takes one per note. Any token lifts that, even one with no permissions.

## Open the repository

On the start page, click **Open from a repository → Connect repository…** and fill in:

| Field | What to enter |
| --- | --- |
| **Repository** | `owner/repo`, or paste its GitHub URL. A `…/tree/<branch>/<folder>` URL fills in the next two fields. |
| **Branch** | optional; the default branch if left empty |
| **Vault folder** | optional; the vault's folder inside the repository, e.g. `Endeavour_PlayerVault` |
| **Access token** | see [above](#for-each-player-create-an-access-token) |

The vault then appears on the start page with a **GitHub** badge and reopens without the token, until the token expires. Set it up once per browser and device. Editing is on right away if the token may push to the repository; there is no lock to click.

## Saving changes

Edits show up at once and are collected; everything collected goes into **one commit** under your account:

- ⏱️ about **5 minutes after your last change** (each change restarts the wait),
- 🚪 when you leave the page or switch to another app,
- ☁️ or when you click the cloud counter in the header.

[[Campaign Log]] edits by the DM go out faster: **15 seconds** after the last change, so the players see them quickly.

Rapid clicks never turn into a stream of commits, and a value changed back needs no commit at all. If the tab closes first, the unsaved edits stay in the browser and go out on the next visit.

A character's first [[Journal]] entry creates `Tagebuch <Name>.md`. The new note goes out with the same commit (listed as `created Tagebuch <Name>.md`); until then it already shows in this browser, also after a reload. If a teammate created the note meanwhile, theirs is kept and only the journal is added.

The **cloud** next to the lock shows where things stand:

| Cloud shows | Meaning |
| --- | --- |
| ✓ check mark | everything is saved |
| ↑ arrow and a number | unsaved changes; click to save now |
| ⟳ spinning | saving |
| red | saving failed; click to retry, the tooltip says why |
| orange | conflict, see below |
| **Offline** | no connection; changes stay in this browser and are committed once you're back online |

### Offline

After one visit, the app opens without a connection, and so does a GitHub vault you opened before: its notes and the repository's file list are kept in the browser. Editing stays on (the app remembers that your token may push), changes are collected as usual, and the cloud shows **Offline** until the connection is back; then they are committed. What others changed meanwhile shows up on the next load online.

When a new version of the app is out, a small notice offers **Reload**. Nothing reloads by itself, and unsaved changes are kept.

### When teammates edit too

Each commit builds on the branch as it is *now*: the edited notes are re-read and only the keys you changed are patched in, so whatever others pushed meanwhile is kept. If someone changed the *same* value, nothing is saved. A dialog shows both values, and you pick whose win.

### What the commits look like

Conventional Commits with the character as scope, naming the player and the app:

```
chore(dummy-charakter): update hp and mana

Dummy Charakter:
- hp.current: 14 → 13
- spellcasting.mana.current: 9 → 7

Edited-by: @WalSplitter
Via: D&D Companion <https://github.com/WalSplitter/dnd-companion-web>
```

## Chronicle

For a vault from GitHub, the character list gets a **Chronicle** tab. It reads the repository's commit history back into play sessions: for every character, what each value was at the start of the session and what it was at the end, and how many changes it took.

- A session ends after **8 quiet hours**, so a game night past midnight stays one session.
- Commits not made by the app are grouped per author as **Edited by hand**, with a link to GitHub.
- **Load older sessions** reaches further back.

## Privacy and security

> [!IMPORTANT]
> The token is stored **in this browser only** (IndexedDB) and sent **only** to `api.github.com`, which the app talks to directly. There is no server in between.

- Notes and images are cached in the browser by content hash, so the next visit only downloads what changed.
- **Remove from list** on the start page forgets the repository and its token. Revoke a token on GitHub when you no longer need it.

---

Next: [[Owlbear Rodeo]] · Back to [[Home]]
