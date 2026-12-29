# Changelog

Every release of apogee-mail, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.6.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.6.0 (2026-12-29)

Needs grav 1.24.0 or later.

- Written-out lists: `new FailoverTransport(a, b)`, `new RoundRobinTransport(a, b)`, and
  `cc(...)` and `bcc(...)` with several addresses. The array forms stay.
- **Fixed: `SendmailTransport` wrote each mail to a file in the temporary folder**, left
  there when the command could not run. The mail now goes to the command through a pipe.
- The plain text made from an HTML mail takes time in line with its length: it was
  put in lower case again for every link, style and script.
- The plain text of a link written `<A HREF="…">` has its address.
- `ArrayTransport` numbers its messages safely when several threads send.

## 0.5.0 (2026-12-18)

### Security

- **Breaking:** a `MailMessage`'s `line()`, `greeting()`, `salutation()` and `action()`
  text is shown as it is. It was read as Markdown and HTML before, so a user's name in a
  notification could put links and images of their own into your mail, use the theme's
  components (`@button`), and, where the mailer has views, run template tags (`{{ }}`).
  For Markdown of your own, use the new `markdown()`; `MailText.escape(text)` makes a
  user's words safe inside it and inside a mailable's Markdown. (apogee-view issue #2,
  reported by @Steiner-254.)
- A button's address may hold commas and brackets (it was cut short there), and may not
  be a `javascript:`, `vbscript:` or `data:` one.
- Uses apogee-view 0.3.0, where `@json` is safe inside a script.

## 0.4.0 (2026-12-15)

### Breaking changes

- Notifications move to their own package, apogee-notifications, with Laravel's
  feature set; import it alongside this one (an Apogee app gets both). Breaking:
  `Notification`, `Notifiable`, `NotificationSender` and the rest are no longer
  here. `MailMessage` stays.
- `MailMessage` has `from`, `replyTo`, `bcc`, `mailer`, `tag` and `metadata`.
- No longer depends on grav-db.

## 0.3.3 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-support 0.2.1, apogee-queue 0.3.4, apogee-view 0.2.2, apogee-http 0.3.1, apogee-container 0.2.1, apogee-events 0.2.1, grav-cache 0.2.5.

## 0.3.2 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of apogee-queue, grav-cache.

## 0.3.1 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of apogee-queue, grav-cache, grav-db.

## 0.3.0 (2026-11-25)

Needs grav 1.13.0 or newer.

- Markdown comes from std's `Markdown` (std.text), which this package's own
  converter became; `Markdown.toHtml(text, true)` is the new safe mode.

### Dependencies

- Uses apogee-queue 0.3.1, apogee-view 0.2.1, apogee-http 0.3.0, grav-cache 0.2.2 (from their GitHub tags).

## 0.2.2 (2026-11-21)

### Requirements

- Uses apogee-queue v0.3.0.

## 0.2.1 (2026-11-20)

### Requirements

- Uses the 0.2.1 releases of apogee-queue and grav-cache.

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

## 0.1.1 (2026-11-19)

- Uses the newer releases of apogee-queue, grav-cache, grav-orbit, grav-db (faster row loading and query building in grav-orbit and grav-db).

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

Mail and notifications for [Apogee](https://github.com/venomous-maker), as Laravel's:
