<div align="center">

<h1>lazyldap</h1>

**An LDAP browser for the terminal.**<br>
Profiles, directory tree, searches with standard LDAP filters, and export to Excel or LDIF.<br>
Active Directory, OpenLDAP, eDirectory and any LDAPv3 server.

<sub>by <a href="https://github.com/D4rkDr4gon">D4rkDr4gon</a> · MIT</sub>

<br><br>

<img src="docs/screenshots/browse.png" alt="lazyldap browsing an Active Directory" width="900">

</div>

---

> **Fork notice:** this repository is a fork of [D4rkDr4gon/lazyldap](https://github.com/D4rkDr4gon/lazyldap).
> All credit for the original project goes to [D4rkDr4gon](https://github.com/D4rkDr4gon). This fork provides an
> English translation of the documentation.

lazyldap is an LDAP browser in the style of **Softerra LDAP Browser**, but in the terminal, shaped like
[lazygit](https://github.com/jesseduffield/lazygit): numbered panels, fully keyboard-driven, without leaving the
console (works over SSH). Built in Python with [Textual](https://textual.textualize.io/) and
[ldap3](https://github.com/cannatag/ldap3).

## What it does

- **Connection profiles**: host, port, LDAP / **LDAPS** / **StartTLS**, certificate verification, simple or
  anonymous bind, base DN (or the server's *naming contexts*) and **read-only** or read-write mode.
- **Secure login**: the password is prompted for on connect or kept in the system **keyring** (libsecret). It is
  never written to disk.
- **Directory tree** loaded level by level (with paging), with icons per entry type (users, groups, OUs,
  computers).
- **Attributes** of each entry, with AD binary values made readable (`objectGUID`, `objectSid`, dates) and
  operational attributes one key away.
- **Searches with the same syntax as Softerra**: standard LDAP filter (RFC 4515), base DN, scope and attributes
  to show as columns.
- **Export to Excel** (`.xlsx`) of search results or a subtree, and **export to LDIF**.
- **Editing** (with read-write profiles): edit, add and delete values, create entries (prompting for the
  schema's mandatory attributes), rename, move and delete. AD password change (`unicodePwd`) included.
- **Session log**: every bind, listing, read, search and write with its result.
- Remembers the last profile, the last opened entry and the last search for each profile.
- **Demo mode** with a fake Active Directory to try it without a server.

## Try it without a server

```sh
lazyldap --demo
```

Opens a sample AD (`DC=acme,DC=local`) with users, groups, computers and service accounts, connected in
read-write mode. It does not touch your profiles or your configuration.

## Installation

Requires Python 3.10+ and a terminal with a [Nerd Font](https://www.nerdfonts.com/) (for the icons).

```sh
# with pipx (recommended)
pipx install git+https://github.com/D4rkDr4gon/lazyldap

# or with pip
pip install --user git+https://github.com/D4rkDr4gon/lazyldap
```

On **Arch Linux** the dependencies are in the official repos, so you can run it straight from the clone:

```sh
sudo pacman -S python-textual python-ldap3
git clone https://github.com/D4rkDr4gon/lazyldap
cd lazyldap && PYTHONPATH=src python -m lazyldap
```

Optional: `secret-tool` (package `libsecret`) to store passwords in the keyring, and `wl-copy` / `xclip` to copy
to the clipboard.

## Usage

```sh
lazyldap              # opens on the profile list
lazyldap work-ad      # connects to that profile on startup
lazyldap --demo       # sample Active Directory
```

1. `n` in **Profiles** to create a profile.
2. `enter` to connect: it asks for the password (or takes it from the keyring).
3. Navigate the tree with `j`/`k` and `enter` / `l` / `h`; attributes are shown on the right.
4. `/` to search, `e` in the results to export them to Excel.

### Shortcuts

| Key | Profiles | Directory | Entry |
|---|---|---|---|
| `enter` | connect | expand / collapse | view full value |
| `l` `→` / `h` `←` | | expand / collapse or go up to parent | |
| `/` | | search | search |
| `s` | | reopen last results | reopen last results |
| `n` | new profile | new child entry | |
| `e` | edit profile | rename / move | edit value |
| `a` | | add value | add value or attribute |
| `d` | delete profile | delete entry | delete value |
| `X` | | export (LDIF or Excel) | export entry |
| `y` / `Y` | | copy DN | copy value / copy DN |
| `o` | | | operational attributes |
| `r` | reload profiles | refresh node | reload entry |
| `L` | | session log | session log |
| `x` | disconnect | disconnect | disconnect |

`1` `2` `3` or `tab` switch panels, `?` shows help, `q` quits.

## Searches

<img src="docs/screenshots/search.png" alt="Search form" width="900">

The form is the same as Softerra's: **Filter**, **Base DN**, **Scope** (subtree, one level, base) and
**Attributes**. The filter is standard LDAP and is sent to the server as is; if you forget the outer parentheses
(`objectClass=user`) they are added automatically.

```text
(&(objectCategory=person)(objectClass=user)(sAMAccountName=jdo*))
(&(objectClass=user)(userAccountControl:1.2.840.113556.1.4.803:=2))          # disabled AD accounts
(memberOf:1.2.840.113556.1.4.1941:=CN=VPN Users,OU=Groups,DC=acme,DC=local)  # members, including nested groups
(&(objectClass=user)(whenCreated>=20260101000000.0Z))                        # created this year
(&(objectClass=inetOrgPerson)(mail=*@example.com))                           # OpenLDAP / eDirectory
```

The attributes you put in **Attributes** (`sAMAccountName, title, department, mail`) are shown as columns.
`enter` on a result opens the tree down to that entry.

<img src="docs/screenshots/results.png" alt="Results with columns" width="900">

## Export to Excel and LDIF

In the results list, `e` exports **all** search results (not just the ones on screen) to an `.xlsx`
spreadsheet:

- **Results** sheet: one row per entry, the DN and one column per attribute (the requested ones, or all);
  multi-valued attributes go one per line within the cell;
- **Search** sheet: server, user, base, filter, scope, count and date — a record of what was searched.

Frozen header, autofilter and everything as text (a DN or a phone number is not converted to a number). The
`.xlsx` is generated with no extra dependencies.

<img src="docs/screenshots/export-excel.png" alt="Exporting results to Excel" width="900">

`X` on the tree exports the entry or the whole subtree to **LDIF** or **Excel**.

## Profiles and passwords

<img src="docs/screenshots/profile.png" alt="Profile form" width="900">

Profiles are stored in `~/.config/lazyldap/profiles.json` (permissions `600`) and **never** contain passwords.
With *Password: Store in keyring* the password is saved with `secret-tool` after the first successful login; if
the server later rejects it, you are prompted again and it is replaced.

**Read-only** is the default mode: the connection is opened read-only and the TUI blocks any editing. For
production, leave it that way.

| File | What it stores |
|---|---|
| `~/.config/lazyldap/profiles.json` | Profiles (`LAZYLDAP_CONF` to use another) |
| `~/.config/lazyldap/theme.json` | Colors (`LAZYLDAP_THEME` to use another) |
| `~/.config/lazyldap/keymap.json` | Remapped keys (`LAZYLDAP_KEYMAP`) |
| `~/.local/state/lazyldap/state.json` | Last profile, last entry and last search (`LAZYLDAP_STATE`) |

## Colors and keys

The default theme is red on black. To change it, create a `theme.json` with any of these keys:

```json
{
  "primary": "#7aa2f7", "secondary": "#3d59a1",
  "background": "#1a1b26", "foreground": "#c0caf5",
  "chip_battery": "#1f2335", "chip_bluetooth": "#24283b", "chip_wlan": "#292e42", "chip_audio": "#343a55",
  "status_ok": "#9ece6a", "status_warn": "#e0af68", "status_error": "#f7768e"
}
```

`primary` is the accent (focused borders, shortcuts), `chip_*` is a ramp of surfaces from dark to light
(fields, selected rows) and `status_*` are the states. If you already have a color JSON from your environment
with those keys, point `LAZYLDAP_THEME` at it and lazyldap will follow your theme.

Any key can be remapped in `keymap.json` using the id shown in the help (`?`):

```json
{ "LazyLdapView.search": "f", "LazyLdapView.export": "ctrl+e" }
```

## Development

```sh
git clone https://github.com/D4rkDr4gon/lazyldap && cd lazyldap
PYTHONPATH=src python -m unittest discover -s tests -v   # tests (use the fake AD from demo mode)
PYTHONPATH=src python scripts/screenshots.py               # regenerates the README screenshots
```

| File | What it is |
|---|---|
| `src/lazyldap/app.py` | The TUI (panels, actions, workers) |
| `src/lazyldap/core.py` | UI-less backend: profiles, keyring, LDAP session, LDIF |
| `src/lazyldap/ui.py` | UI pieces (panels, tables, popups, theme) |
| `src/lazyldap/xlsx.py` | Dependency-free `.xlsx` writer |
| `src/lazyldap/demo.py` | The fake Active Directory used by `--demo` |

Every LDAP operation runs in a separate thread with a lock on the connection, so the interface does not freeze
on a slow server. Demo mode uses ldap3's mock server with the Windows Server 2012 R2 schema; that mock does not
evaluate extended matching rules (filters with OIDs), whereas a real AD does.

## License

[MIT](LICENSE)
