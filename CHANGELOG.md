# Changelog

The console's versions (`VERSION`; the image
`ghcr.io/ruby-asterism/asterism-console:<version>` carries the same
number). Each version says what an update needs (docs/install.md,
"Updating"). Database migrations run when the console starts; going back
to an older version across a migration means restoring the backup made
before the update (from 0.1.3, `deploy/vps/update.sh` takes it and prints
the command that goes back).

## Unreleased

What an update needs: nothing but the update (no migration, nothing in
nginx or `.env`).

- **The Web Studio link says until when its pass can be used.** The
  console adds the pass's expiry (Unix seconds) at the end of the link's
  fragment, `&zenoh_pass_until=<s>`, so the `ASTERISM_BROWSER_PAGE` in
  `.env` stays as it is (a template may put it elsewhere with `{until}`).
  The browser build from this version takes its pass as soon as it loads
  (before, only when an Asterism app first connected, which could be after
  the 10 minutes a pass waits: the door then refused it and the page said
  nothing useful), and when the door refuses it, says whether the pass had
  expired (and when) or was taken by another page or revoked. A page
  without the expiry in its link, or an older page with it, works as
  before (an older page leaves `zenoh_pass_until` in its address bar).
  Checks: `test/controllers/browser_page_open_test.rb` and
  `browser_passes_controller_test.rb`.

## 0.4.6

What an update needs: nothing but the update (no migration, nothing in
nginx or `.env`).

- **Fixed: a short command's output sometimes did not show in the
  Terminal.** A command that ends quickly (`ls` after `cd` in a machine,
  `cat`, `node list`) now and then went back to the prompt without its
  output. The bridge sends a command's output and its end one after the
  other, but Action Cable hands two messages that come close together to
  the socket from a pool of threads (Solid Cable's listener posts each to
  the stream event loop's pool, then to the worker pool), so the page got
  the end first and dropped the output that came after it. Every message
  about a command now has its number (`seq`), and the page handles them in
  that order (one that comes early waits for those before it; a gap not
  filled in 2 s is passed over). A page or a bridge of 0.4.5 with the
  other of this version works as before. Measured by hand on a local
  console: 18 of 900 short commands lost their output before, none of 600
  after (the messages still came swapped 7 times). Checks: the bridge's
  tests (the numbers), and `HEADLESS_SCRIPT=terminal_order.js
  script/headless/run` (the page given swapped messages).

- **The Terminal's page**: the terminal sits in a framed area with a
  margin, as wide as the window up to 132 columns (centred), as tall as
  what is left of it; its columns and rows still follow the area. The
  note above it is one line (`help`, Tab, the history, Ctrl-C) with
  "More" for the rest (who may run what, the Call log, `remote`, `exit`,
  `get`, `put`), and "in <node>" beside the connection's state while the
  page is in a machine.

## 0.4.5

What an update needs: nothing but the update (`./update.sh 0.4.5`). Two
migrations that add columns (users, relay_peers, terminal_sessions,
terminal_commands; nothing existing changes). The router's configuration
gets a shared deny of the remote shells' calls (below): the update's setup
writes it and restarts the router, as Apply does. Nothing in nginx (its
`client_max_body_size 300m` already lets a `put` through); `.env` may set
`ASTERISM_RSHELL_FILE_MAX_BYTES` (the largest file of `get` and `put`,
16 MB when unset) and `ASTERISM_RSHELL_FILE_KEEP_SECONDS` (600). The files
of `get` and `put` wait in `storage/rshell_files` (under the storage
volume, like the transfers). Nobody may use the remote shell until an
admin says so: Admin > Users, "Remote shell", per user, and "Remote shell
from the console" on each machine's row (Admin > Members) or user's
browser (Members > Browsers), then Apply. The machines need a Family mruby
firmware with the remote shell (its `ver` says `remote shell: 3`; no
firmware release has it yet). docs/install.md, "From 0.4.4 to 0.4.5".

- **Fixed: the receivers' lists reach the machines again.** From 0.4.0 the
  bridge could not send a machine (or a user's browser) its lists of who
  may send it files and apps (Members, "Receives files from" / "Receives
  apps (checkpoint) from"): every send failed with `NoMethodError:
  undefined method '[]' for module Asterism`, so a machine kept the lists
  it had before 0.4.0, or none, and the row showed that error instead of
  "has this list". After the update the bridge sends every list again: to
  each machine whose transfer app is on the network when the bridge
  starts, and to the others when their transfer app appears (receiving,
  sending or the remote shell switched on in the Receiving app). Nothing
  is to be done by hand; a row that still shows the error belongs to a
  machine that has not been on the network since.

- The Terminal's remote shell (docs/terminal.md, "The remote shell"):
  `remote <node>` goes into a Family mruby machine whose owner turned its
  remote shell on, and the lines typed run there (`ls`, `cat`, `ps`, `cp`,
  `rm`, `kill`, `open`, ...) until `exit` or Ctrl-D; `remote` lists the
  machines. Tab completes on the machine (names with blanks too), long
  output comes in pieces, Ctrl-C stops between them, a change outside
  `/home`, `/app`, `/mnt/sd` and `/tmp` is asked about first (y/N). Every
  line is in the call log with its machine.
- Files in the remote shell (docs/terminal.md, "Files: get and put"):
  `get <file>` brings a file of the machine to the browser (a link for
  the user who asked, once); `put [<folder>]` opens the file chooser, and
  files dropped on the Terminal are put too, written on the machine under
  a hidden name until whole. A file of the same name is asked about (y/N).
  At most `ASTERISM_RSHELL_FILE_MAX_BYTES` (16 MB) a file. A long `cp` on
  the machine shows its progress and stops on Ctrl-C. Both are in the call
  log with the paths and sizes.
- Who may, per user: Admin > Users, "Remote shell": none (the default,
  admins too), read only, read and change.
- Which machines let the console in: "Remote shell from the console" on a
  member's row (and a user's browser), sent to them with the receivers'
  lists as the kind `rshell` (Apply after ticking it: the mark gives the
  row's transfer keys in the router, as the lists do). The lists sent now
  always carry `rshell` (empty when not ticked). A machine takes the
  console's list only over a checked connection (a tls/ router with
  certificates, or a browser the door connected with its user's
  certificate).
- A refusal of the machine names it once in the Terminal (a `get` of a
  key's place said `<node>: <node>: ...`).
- The router: every subject other than the console whose rules would let
  it query a machine's `transfer/rshell` gets the shared deny
  `no_rshell_calls`. No call permission covers `<node>/transfer/rshell`
  any more (the page's calls and the Terminal's `call` are refused).

## 0.4.4

- The router of `deploy/vps` is zenohd 1.10.2 (`eclipse/zenoh:1.10.2`; it was
  1.10.1). 1.10.2 builds on rustls 0.23.45, which no longer accepts TLS 1.3
  handshake messages sent at the wrong encryption level (GHSA-2mjx-qc3c-rqvc);
  the router's mTLS port is what the outside reaches. Its configuration keys
  are those of 1.10.1 (DEFAULT_CONFIG.json5 differs in comments only), so the
  file the console generates is unchanged. Checked with zenoh-pico devices'
  simulation, the tutor's and the chat's tests against a local 1.10.2.
- No change in the console itself. An update restarts the router: the nodes
  reconnect by themselves.

## 0.4.3

- The image is built on Ruby 3.4.13 (`ruby:3.4.13-slim`; `.ruby-version` too),
  for the Regexp and String case conversion fixes announced on 2026-11-18
  (heap overflows, a double free and out-of-bounds reads in Ruby
  3.4.0-3.4.12). No change in the console itself, no migration:
  `./update.sh 0.4.3`.

## 0.4.2

What an update needs: nothing but the update; one migration that adds a
table (empty), nothing in nginx, `.env` or the roles. Until a role is
picked for a user, the router's configuration is the same as 0.4.1's.
docs/install.md, "From 0.4.1 to 0.4.2".

- Roles for some users' browsers: on Members > Browsers > Edit an admin
  ticks roles for one user (the roles not marked "Browsers have this
  role"). The router gives them only to the page the door connects with
  that user's certificate (`wasm-<handle>`), with `${node}` its own name and
  its calls under its own name; never to the other browsers or to the
  shared `ws/` subject, so a page that comes through `ws/` cannot reach
  what they open under any name. The Browsers page lists each user's
  roles, a role's page what it becomes for each such browser. For
  asterism-tutor (Family mruby's AI helper), whose role `tutor` a parent
  gives to some browsers only. The roles every browser has, and what a
  page through `ws/` may do, are as before.

## 0.4.1

What an update needs: nothing but the update; no migration, nothing in
nginx, `.env` or the roles. The update's setup writes the router's
configuration and restarts the router. docs/install.md, "From 0.4.0 to
0.4.1".

- The console's own profile reaches others through the cloud router: its
  certificate gets, on its own node's key only
  (`asterism/<console node>/@profile`, `ASTERISM_CONSOLE_NODE`), the
  queryable, the replies and the put, and the others' queries to it. Until
  now it could only read the nodes' profiles, so another member (`asterism
  node list`, a board) saw the console without its kind, name and icon (an
  omission since 0.3.3). It still cannot answer or put another node's
  profile.

## 0.4.0

What an update needs: **every node moves to Asterism wire protocol 2 with
it** (the asterism gem 0.14.0, asterism-games 0.23.0, the boards'
firmware, the browser build); six data migrations on the roles (they add
lines; a spectator's old spectate lines are replaced); the update's setup
writes the router's configuration and restarts the router. Going back to
0.3.21 needs the update's backup (`./update.sh 0.3.21 --restore <it>`):
the role migrations are one-way. Nothing in nginx or `.env`.
docs/install.md, "From 0.3.21 to 0.4.0".

- Asterism wire protocol 2 (asterism 0.14.0, the connection object): the
  bridge reads the applications' own profiles (`@profile`, one get for
  `status;pubs;types`), follows their `@status` and `@pubs` puts, and
  forgets what an application declared when its token leaves. A node of
  protocol 1 shows without its status and topics.
- The graph: an application's details list the topics it streams with
  their types; the shared places (`asterism/<node>/@shared/**`, the
  network's `asterism/@shared/**`) are drawn as places with dashed lines
  from the applications that declare keys there; an application of another
  protocol (its token says so: `asterism/<node>/<app>/protocol/<n>`; a
  token without the number is protocol 1) is drawn in a red box,
  "<app> (protocol N)".
- Recordings (MCAP) keep each value's encoding, sequence number, the
  sender's time (publish_time; the router's time without it) and the
  declared type as the channel's schema; a channel per sender's run
  (`asterism_run`), a shared key a channel per key and sender
  (`asterism_from`); the gaps in a sender's numbers count as lost.
  Playbacks put the values back with their attachments. The Asterism log
  line's `time` is read as ms since 1970.
- The router's rules for the console's certificate: the query of
  `asterism/*/*/@profile`, the subscriptions to `asterism/*/*/@status`,
  `asterism/*/*/@pubs`, the shared places (subscription and put, for
  recordings, watches and playbacks); no more query of `@status`.
- Roles (data migrations, in this order; each says
  `relay role <name> (...): ...` for a role it changed, and changes
  nothing run again): `match` gets `asterism/${node}/*/@profile`,
  `@status`, `@pubs` in "Read and write" and `asterism/@shared/**` in
  "Read" (new consoles have them from the start); a "Read and write"
  `<prefix>/*/@status` (games-host) gets `@profile` and `@pubs` beside it,
  a "Read" one (viewer) `@pubs`; an "Ask" `<prefix>/*/@status` becomes
  `@profile` (and "Read" gets it); a "Read" `asterism/**` (viewer) gets
  both shared places; a "Read and write" `<prefix>/spectate/**`
  (games-host) gets `<prefix>/@shared/**`, `<prefix>/room$*`,
  `<prefix>/room$*/**`; a spectator's spectate lines become the spectate
  keys on the host's shared place, the senders' `@profile` / `@pubs` and
  the calls of their `spectate` object under its own name; a line that
  names an application's key exactly (`asterism/*/game` of games-host) gets
  `<line>/protocol/*`; a spectator reads the tokens of the applications
  that put the spectate keys (`<prefix>/games/protocol/*`,
  `<prefix>/room$*/protocol/*`), so its `asterism topic list` shows them.
  Role lines may use Zenoh's `$*` (`room$*`).
- The subscribers' declarations reach the publishers: every registry row,
  browser certificate and the browsers' ws/ entrance share one rule
  (`subscribers_out`, egress `declare_subscriber` on `asterism/**`,
  `asterism/*/@shared/**`, `asterism/@shared/**`). A protocol 2 topic goes
  out through a declared publisher, which sends only while it knows of a
  matching subscriber; the router dropped the declaration of a reader whose
  key has a wildcard node (the commentary's `*/@shared/spectate/*/state`,
  the console's `asterism/**`), which then got nothing unless a named
  reader was there too. It tells a node the key expressions others
  subscribe to, nothing more. Generated with the router's configuration:
  the update's setup writes it, no migration.
- The image can be built before an asterism release is out:
  `ASTERISM_GEMS=git ASTERISM_REF=<commit>` (Gemfile, Dockerfile build
  args, `docker-compose.build.yml`; docs/install.md "Building the image
  yourself"). The published image takes asterism `~> 0.14` from
  rubygems.org. The image keeps the lock its build resolved (`COPY . .`
  no longer puts the checkout's back).
- The console's inbox for files (`console/transfer`) puts the protocol 2
  application token (asterism 0.14.0's `Asterism::Transfer::Endpoint`):
  before, every protocol 2 program said it spoke protocol 1.

## 0.3.21

What an update needs: nothing.

- Members: on "Register a client" and a client row's Edit, ticking "No
  expiry" greys the certificate days and makes them read-only; unticking
  gives them back (without JavaScript the field stays as it is and the
  days of such a row are ignored, as before). The row's page says
  "Certificate lifetime": "no expiry" for such a row, without its days.

## 0.3.20

What an update needs: one migration (a column on `relay_peers`; going back
needs the update's backup). Nothing in nginx, `.env` or the roles. The
update's setup makes the CA's certificate again without an end, once
(docs/install.md, "Updating from an earlier deployment").

- Certificates without an end, per client: "Register a client" and a
  client row's Edit have "No expiry" (off by default; the certificate days
  stay the default). The certificates issued for such a row end
  99991231235959Z (RFC 5280's "no well-defined expiration date",
  GeneralizedTime); the members' list, the row's certificates and the
  Browsers page say "no expiry" for such an end. Such a client is stopped
  by disabling or removing its row and applying: the router's ACL leaves
  its name out. Browsers' and rooms' seats' certificates keep their
  lifetimes.
- The CA certificate has no end: the signer makes it again with the same
  key, subject and extensions (`POST /ca/no-expiry`), so the certificates
  it signed keep validating; the update's setup asks for it once and says
  so, the signer logs it and keeps the certificate before as
  `ca.pem.until-<date>`. A new CA has no end from the start.
  `ASTERISM_CA_NO_EXPIRY=off` (`.env`) leaves the CA certificate as it is.
- Checked with zenohd 1.10.1 (rustls): a certificate without an end, signed
  before or after the CA certificate was made again, connects with mutual
  TLS and passes the ACL, also with the CA certificate before on either
  side, and holds its link (`close_link_on_expiration`); one of another CA
  is refused. Mbed TLS 3.6 (the ESP32 boards' and the native build's)
  parses and verifies the year 9999 and completes the handshake with it.

## 0.3.19

What an update needs: one migration (a new table, `remembered_browsers`;
going back needs the update's backup). Nothing in nginx, `.env` or the
roles. The door and the console must be the same version (the door's word
has one more field; an older door sends every page through the shared
connection).

- A page opened later takes the name over (T8c, docs/g1_5.md "Browsers the
  router tells apart"): every page a user opens from the console is
  `wasm-<handle>` (no more `_2`); the door gives the name and the
  certificate to the page opened last and closes the earlier page's
  connections with it. That page connects again through the shared
  connection, without files, and its notice says it was taken over
  (`taken_over`), which Family mruby's browser build shows on its Network
  line.
- Remembering a browser for the TOTP code (T8c): the code page has
  "Remember this browser for 30 days" (off by default). A browser
  remembered signs in with the password alone (asked every time, as
  before) until then; the account page lists such browsers and forgets one
  or all. A new password or any change to TOTP forgets them all.

## 0.3.18

What an update needs: one migration (four columns on `users`; going back
needs the update's backup) and two lines in nginx's `asterism-router.conf`
(docs/install.md, "Unreleased"). The update's setup makes the users'
browsers' certificates and restarts the router on them.

- Browsers the router tells apart (T8, docs/g1_5.md "Browsers the router
  tells apart"): each user with a handle has a certificate for its browser
  node (`wasm-<handle>`), made on the server when the handle is chosen
  (Admin > Members > Browsers makes the missing ones); the browser never
  has it. The pass check tells the door whose page it is (a word signed
  with the console's key), and the door connects the user's own page to
  zenohd's mutual-TLS port with the certificate, as it does for a room's
  seat: the router sees that page as a subject of its own, with the roles
  marked for browsers (`${node}` its name), writes under its name and
  calls under its name only. A second page, a page before the apply and an
  older link go on through the shared ws/ connection. A page from Family
  mruby's browser build that asks is told which (a Text message before
  Zenoh's first batch), and its Network panel says so.
- Files with verified browsers: the "Receives files from" lists offer the
  browsers with a certificate, a browser has the same lists (Members >
  Browsers, Edit), and the apply makes their ACL lines as for the members;
  the bridge sends a browser its list. The shared connection is refused
  every transfer key (`asterism/*/transfer/**`).
- A user whose handle changes loses the old certificate at once; one that
  waits for the apply says so on the account page.

## 0.3.17

What an update needs: nothing (no migration, no change to nginx or `.env`).

- A member machine with receiving off (Family mruby T7: `enabled` in its
  receive.toml, the Receiving app or the shell's `areceive`) shows on the
  row's page, "The list on its machines": a machine whose transfer app is
  not on the network says "not sent yet: its transfer app is not on the
  network (receiving may be off on that machine; ...)", and one that took
  the list while receiving is off says "..., but receiving is off there"
  (the machine's answer to `policy_set` carries `receiving`; the bridge
  keeps it on the row). docs/files.md, "Receiving on the machine".

## 0.3.16

What an update needs: one migration (four columns on the members' rows;
going back needs the update's backup). No change to nginx or `.env`. An
apply is needed only after choosing who a machine receives from (the ACL
lines come from the lists).

- Who a machine receives files from, per member (T6, docs/files.md "Who a
  machine receives from"): a row's Edit chooses, per kind (files, apps
  moved here), the members' nodes (and the console) its machines take
  files from, or patterns (`fmruby-*`, `*`). The apply makes the router's
  lines from them: the senders' ask line on the receivers' inboxes (with
  the reply), the receivers' transfer keys. The bridge sends each machine
  its list (`<node>/transfer/inbox` `policy_set`) when it changes, when the
  machine appears, and every 10 minutes; the row's page shows what each of
  its machines holds, or why it did not take it.
- A Family mruby machine keeps the list in its receive.toml (a part of its
  own below a mark, written only when it changes) and decides on it, also
  while the console cannot be reached; it takes the list only from the
  console's node over a connection with its certificate (a `tls/` router).
  On a connection without certificates (a home router, peer to peer) it
  refuses it, and the row says so.
- The members' marks for files with the console stay as they were.

## 0.3.15

What an update needs: one migration (two new tables; going back needs the
update's backup), and the asterism gem with the command line on a
connection given (0.13.0; the image takes it from
rubygems.org). No change to nginx, the router or `.env` (three optional
limits, below).

- The bridge prints its times (the Terminal's output among them) in `CONSOLE_TIME_ZONE`, as the pages do (it was the container's zone, UTC).
- The Terminal (`/terminal`, "Terminal" in the menu; VT1, VT2,
  docs/terminal.md): the asterism gem's command line in the page
  (xterm.js 6.0.0, vendored): `node list`, `tree`, `object info`,
  `status get / echo / hz`, `object get / echo`, `watch`, `ping`, `call`
  ..., with the command line's output and colours at the page's width,
  Tab completion (its `__complete`: commands, verbs, options, the names
  on the network, an object's methods), the history (up / down, kept in
  the browser) and Ctrl-C. The bridge runs each command on its own
  connection (the console's node and certificate), a thread each, and
  sends the output to that page only.
- Who may run what: the commands that read, every signed-in user; `call`
  and `ping --call`, when a call permission allows the object and the
  method (the page's rows; checked by Rails, by the bridge and by the
  command line's own parse). Never a shell: a line is split into words and
  handed to the command line; a first word not in its table (`ls`), `mcp`,
  `completion` and the options that choose another connection (`--router`
  ...) are refused with the reason, as is a `--timeout` over 30 s.
- The record: every line typed (refused ones too) is kept with the call
  log ("Call log" > "Terminal commands": who, when, the line, read or
  call, how it ended, the exit code and reason, the time, the start of the
  output). No page removes them; they are kept as long as the call log's
  rows.
- Streams (`watch`, `echo`, `hz`) run until Ctrl-C or the page is closed
  (the page leases a token; the bridge stops what a closed page ran). At
  most `ASTERISM_TERMINAL_PER_USER` (3) per user and `ASTERISM_TERMINAL_MAX`
  (12) in all; a command that prints more than
  `ASTERISM_TERMINAL_MAX_OUTPUT` (4 MB) is stopped.
- On the Terminal page alone styles may be inline (xterm.js puts `<style>`
  elements of its own into the page); scripts keep the nonce.
- A migration test quiets its own migration only (it made another
  migration test fail when both ran in the same worker).

## 0.3.14

What an update needs: one migration (going back needs the update's
backup), then an apply (Admin > Members): the router's lines for files are
made from the members' marks now. Delete `ASTERISM_TRANSFER_FROM` from
`.env` after the update (the migration reads it once).

- Files with the console per member (T4b, docs/files.md): a row of Admin >
  Members has two marks, "May send files to the console" and "Receives
  files from the console", for the nodes it speaks for. The bridge takes
  files from the first (read again every 2 seconds), the Files page sends
  to the second, and the cloud router's ACL gets their lines from the
  registry on apply: an ask line
  `asterism/<console>/transfer/inbox/call/<node>` (the query from the
  node and the reply to it on the same keys), and the rw lines
  `asterism/<node>/transfer` and `asterism/<node>/transfer/**`. No role
  needs editing for files any more. The Members list, a row's page (with
  the lines in the ACL) and the Files page ("Taken from", "On the network
  now and allowed") show the marks.
- Gone: `ASTERISM_TRANSFER_FROM` and the call permissions' "Allow sending
  files" (their column `kind`). The migration marks the members that speak
  for a node a file row's pattern matches ("Receives files from the
  console") and those `ASTERISM_TRANSFER_FROM` matches when it is still
  set ("May send files to the console"), says each pattern that matches no
  member in its output (the console's log), then deletes the file rows and
  the column. The call rows stay as they are. The bridge says so when
  `ASTERISM_TRANSFER_FROM` is still set.
- Tests: the migration (marks, patterns that match nobody, back down), the
  ACL lines (and what zenohd decides with them), the form, list and page
  of a member, the Files page's suggestions and senders, the bridge taking
  a mark set or cleared while it runs.

## 0.3.13

What an update needs: the asterism gem with `Asterism::Transfer::FileInbox`
and `Endpoint` (0.12.0). Two migrations (going back needs the
update's backup). `.env`: `ASTERISM_TRANSFER_FROM` to let machines send to
the console (optional). The router's rules: a role for the machines that
send to the console or receive from it (docs/files.md, "On a server").

- Files (`/files`, docs/files.md): send a file from the browser to a
  machine (`<node>/transfer/inbox`, its `/home/inbox/` or `/sd/inbox/`;
  overwrite or `name(1)` beside; progress and Cancel), receive the files
  the machines send to `console/transfer/inbox` (`storage/transfers/inbox`,
  admins list, download and delete them), and a record of both
  (`file_transfers`: who, when, the file, size, SHA-256, the node, the
  result). The bridge carries them with `Asterism::Transfer` (pieces
  resent from the receiver's position, the whole checked by SHA-256).
- The call permissions have a kind: "call" (every existing row) or "file"
  ("Allow sending files": the nodes the page may send files to). A file
  row allows no call and a call row lets no file go. Migration: the column
  `kind`, default "call".
- Settings: `ASTERISM_TRANSFER_FROM` (who may send to the console; unset:
  nobody), `ASTERISM_TRANSFER_INBOX_MAX_BYTES` (1 GB),
  `ASTERISM_TRANSFER_UPLOAD_MAX_BYTES` (256 MB), `ASTERISM_TRANSFERS_DIR`,
  `ASTERISM_TRANSFERS=0` (the bridge leaves files out).
- Tests: the rows, the page (who sees and cancels what, the received files
  for admins, refused names and nodes), the bridge's side over a stand-in
  connection (receive, refuse, send, overwrite, the permission removed on
  the way, cancel), the call permissions' kinds.

## 0.3.12

What an update needs: `./update.sh 0.3.12`. One migration (going back
needs the update's backup). No change to `.env`, nginx or the router's
configuration, and no apply. docs/install.md, "From 0.3.11 to 0.3.12".

- The apps "Launch Web Studio" may start are a list of their own, kept by
  an admin under Admin > Studio apps (`/admin/studio-apps`: a path in the
  same characters as before, an optional label and an optional order).
  Make a pass offers "Nothing" and these, and `POST /passes/open` takes
  nothing else, as before. The rooms' page offers them after
  `ASTERISM_ROOM_APPS`, as it offered the roles' apps.
- A role is permissions only: "Opens in a browser page" is gone from the
  roles' pages, and "Browsers have this role" stays. Migration:
  `browser_apps` is made, every app a role named is copied to it (not
  blank, each path once, labelled with the name of a role that names it,
  one marked for the browsers if any), then `relay_roles.browser_app` is
  dropped. The roles, their rows and the router's rules do not change.
- Documents: README, docs/install.md (section 12, the rooms' apps),
  docs/g1_5.md, docs/rooms.md and docs/v4.md speak of the Studio apps.
- Tests: the page (admins only, `CONSOLE_ADMIN_NETS`), the order of the
  list, Make a pass offering it, open refusing an app not on it, and the
  migration copying the roles' apps (`test/db/browser_apps_out_of_roles_test.rb`).

## 0.3.11

What an update needs: `./update.sh 0.3.11`. No migration, no change to
`.env`, nginx or the router's configuration. docs/install.md, "From 0.3.10
to 0.3.11".

- The image is built on Ruby 3.4.11 (`ruby:3.4.11-slim`, Debian 13; it was
  Ruby 3.2.6 on Debian 12): Ruby 3.2 is past its end of life. Its
  ca-certificates no longer carries the emSign ECC Root CA - G3 (the
  eMudhra intermediates of October 2026). The checkout's `.ruby-version`
  is 3.4.11. The Asterism gems in the image are the same as in 0.3.10.
- `Gemfile.lock` in the image belongs to the `rails` user: on Ruby 3.4,
  RubyGems runs the Bundler that `Gemfile.lock` names (4.0.6), which
  touches the lock at every start; owned by root, the console and the
  bridge stopped at boot.
- Documents:

- docs/rooms.md, "Watching the tables from outside" (asterism-games
  0.18.0): the game host puts each table with the four mahjong hands on
  `asterism/<host>/spectate/<table>/state` (a room's table as
  `room<slot>-<table>`), outside the players' role and every room. The
  role `games-host` gets two more lines (`asterism/${node}/spectate`,
  `asterism/${node}/spectate/**`); a new role `spectator` (Read
  `asterism/*/spectate`, `asterism/*/spectate/**`, Watch `asterism/**`)
  reads them with the command line, the viewer role with the command line
  and the MCP bridge. docs/g1_5.md says the viewer reads them.
- `test/lib/relay/spectate_roles_test.rb` asks the router's rules who
  receives the spectate keys: the host writes them, a spectator and a
  viewer read them, the players, the browsers and the rooms' seats do not.


What an update needs: `./update.sh 0.3.10`. No migration, no change to
`.env`, nginx or the router's configuration. docs/install.md, "From 0.3.9
to 0.3.10".

- The image takes asterism 0.8.0 from rubygems.org (the Gemfile's
  `ASTERISM_GEMS=rubygems` line: `~> 0.8`, was `~> 0.7.1`); asterism-zenoh
  stays 0.4.1. Wire protocol 1 as before: nothing changes in what the
  console shows or how it talks to the nodes (the applications' statuses
  in the graph's details, the rooms, the door). The development Gemfile
  takes the checkouts next to the repository as before (asterism 0.8.0
  in `Gemfile.lock`).

## 0.3.9

What an update needs: `./update.sh 0.3.9`. No migration, no change to
`.env`, nginx or the router's configuration. docs/install.md, "From 0.3.8
to 0.3.9".

- A page that comes back is the same person (docs/rooms.md, "Coming
  back"): the browser build keeps its room secret in the browser, so a tab
  closed and opened again asks for its seat with the same secret and gets
  the same seat (the same node ID) as before. Such a seat request now cuts
  the connections still on that seat (what is left of the closed tab, or
  the other tab of the same browser: the newer page takes the seat), with
  close code 4403, after which the older page reads its seat as gone. A
  page's own sessions and reconnections send no seat request and cut
  nothing. A secret the door does not know gets a free seat as before.
  Neither the secret nor its hash is ever logged.
- Compatible both ways: a page that does not keep its secret is a new
  person as before, and a door before 0.3.9 gives the same seat for the
  same secret without cutting anything.

## 0.3.8

What an update needs: `./update.sh 0.3.8`. One migration (going back
needs the update's backup). No change to `.env`, nginx or the router's
configuration. docs/install.md, "From 0.3.7 to 0.3.8".

- The rooms made through one invite link see each other's game records
  (docs/rooms.md, "Invite links"; with asterism-games 0.16.0): each invite
  link has a group, a random string unrelated to its secret, and
  `rooms.json` gives it to each room made through the link (`"group"`).
  Rooms made by an admin get none. The secret and its hash are never in
  `rooms.json`. Migration: `room_invites.records_group` (the existing
  links get one).
- A game host before 0.16.0 ignores `"group"`; asterism-games 0.16.0 with
  a console before 0.3.8 (no `"group"`) keeps each room's records to the
  room, as before.

## 0.3.7

What an update needs: `./update.sh 0.3.7`. No migration, no change to
`.env`, nginx or the router's configuration.

- A link the console shows only once (an invite link when it is made, a
  room's link on the admin's room page and on the invite link's page) is
  set apart in the warning colours, says that it cannot be shown again,
  and has a "Copy the link" button.

## 0.3.6

What an update needs: `./update.sh 0.3.6`. One migration (going back
needs the update's backup). No change to `.env`, nginx or the router's
configuration. docs/install.md, "From 0.3.5 to 0.3.6".

- The exposure check, `bin/asterism-exposure` (docs/exposure.md): asks a
  server from outside, as a stranger would, and compares the answers with
  a YAML list: an HTTP path's status (optionally a text in the body), an
  asset the page loads (`asset_from`: an `/assets/*.css` or `.js` picked
  from the page), and whether a TCP port is `open` or `closed` (a timeout
  or a refusal). Redirects are not followed. One line per check, exit 1
  when one fails. Plain Ruby (net/http, socket, yaml): no Rails, no
  bundle.
- The hosts come from `ASTERISM_EXPOSURE_HOST` (and
  `ASTERISM_EXPOSURE_HOST_<NAME>` for checks with `host: <name>`) or
  `--host`, never from the file, and the output never names them
  (`<host>`; names and addresses are cut out of messages).
- `deploy/vps/exposure.example.yml`: the checks for the example nginx and
  firewall. docs/exposure.md has a GitHub Actions workflow for a private
  repository of your own (every 6 hours and by hand, the hosts in its
  secrets, a failure as GitHub's email); asterism-console's own Actions
  do not run it.
- A message on each invite link (docs/rooms.md, "Invite links"): an admin
  writes it when making the link (the form starts with the message of the
  link made last) and changes it on the link's page in Admin > Rooms; the
  link's page shows it under its heading, above the form. Plain text, at
  most 4000 characters: HTML is shown as text, line breaks are kept (an
  empty line starts a paragraph), no link is made. Optional; links without
  one look as before. Migration: `room_invites.message`.

## 0.3.5

What an update needs: `./update.sh 0.3.5`. Two migrations (going back
needs the update's backup). No change to `.env` or the router's
configuration. nginx: two locations for the invite links' page (copy
`asterism-console.conf`). docs/install.md, "From 0.3.4 to 0.3.5".

- The admin pages "Relay" are called "Members": the menu, the headings,
  and the URLs, `/admin/members/...` (the peers, roles and applies as
  before). The old URLs under `/admin/relay` redirect to the same page
  under `/admin/members`, the query kept. The code keeps the relay's names
  (`Relay::...`, `RelayPeer`).
- The graph's layer "Relay registry" is called "Members" too (the graph and
  a recording's structure page).
- A display name on each row of the registry (optional, up to 40
  characters), set when registering or editing: "Tab5" for
  `fmruby-aaaaaa`. Members lists it next to the name, the row's page and
  the rooms' page (the permanent tables' node) show `Tab5 (fmruby-aaaaaa)`.
  The name (the certificate's common name, the ACL's subject) is unchanged
  and the display name is not in the router's configuration: changing it
  needs no Apply.
- The graph's label of a registered node or router is
  `<display name> (<ID>)`: the row's display name first, else the name
  the node's profile tells (as before), else the ID alone. A room's seats,
  a room's game host and the browser build keep their labels. The bridge
  passes the display name in the node's data `peer` (`display_name`); the
  label is made by `app/javascript/lib/node_label.js`.
- The graph details' "registry" link goes to `/admin/members/peers` (it
  pointed at `/relay/peers`, which did not exist).
- The page "Browser passes" is called "Make a pass" (the menu, its heading
  and title; the admins' list of every pass is "Every pass"), and the
  button "Open the browser build" is "Launch Web Studio" (the menu, the
  page, docs). The URLs (`/passes`, `/admin/passes`) and the settings'
  names (`ASTERISM_BROWSER_PAGE`, ...) are unchanged.
- Invite links to make rooms (docs/rooms.md, "Invite links"). An admin
  makes one on the rooms' page (a name, days it works, rooms open at once,
  the apps of `ASTERISM_ROOM_APPS` it may open), sees it shown once
  (`/invite#invite=<secret>`; only the secret's SHA-256 is kept), lists
  them (until, rooms open, rooms made) and revokes one, optionally closing
  its open rooms. Whoever opens the link, without an account, gets a page
  that only makes rooms (one of its apps, 3 hours unless said, at most 12,
  an optional name), shows the room's link once, and lists and closes the
  rooms of the same invite link. Refusals say why (ended, revoked, its
  limit, every slot taken). Rooms made so take free slots like any other;
  the rooms' page says which invite link made each. Secrets that are no
  invite link's are counted per address (10 in 10 minutes, then 429), every
  try is limited, and nginx's example opens `/invite` to the rooms' door's
  addresses (`asterism-door-allow.conf`).

## 0.3.4

What an update needs: `./update.sh 0.3.4`. No migration, no change to
`.env` or nginx. The router's configuration changes (the console's reading
of the statuses, below): the update's setup writes it from the registry
and restarts the router on it, as Apply does. A game host that should tell
its tables' counts needs a line in its role (below). docs/install.md,
"From 0.3.3 to 0.3.4".

- The applications' statuses (asterism's `asterism/<node>/<app>/@status`:
  a small map an application tells about itself and puts again when it
  changes; a game host's tables' counts) show in the graph's details: an
  app's details have a "Status" row, its node's details one per app that
  has a status. The graph itself (its nodes and lines) does not change.
  The bridge asks each application once when it appears and follows the
  puts (`Bridge::Statuses`); the graph's data `status` is on the apps.
- The router's configuration gives the console's certificate a rule for
  `asterism/*/*/@status` (`console__statuses_in`: its query and
  subscription; `console__statuses_out`: the replies and the puts), as for
  the profiles in 0.3.3 (`**` does not match a chunk that starts with
  `@`). It reads the statuses and writes none; no other subject gets the
  rule.
- docs/rooms.md: the role `games-host` gets `asterism/${node}/*/@status`
  in "Read and write", so that the permanent tables' host (asterism-games
  0.9.0) may tell its tables' counts. Add it to the role on a running
  console (Admin > Relay > Roles, then Apply); without it the host's
  status does not get through and the details show none. A room's host
  tells none (the rooms' rules are unchanged).
- docs/g1_5.md, "Looking only": a viewer role for an admin's `.tar`, with
  which the asterism gem's command line (`asterism nodes / tree / watch`)
  and its MCP bridge see the whole network outside the rooms and the
  router refuses every call (`test/lib/relay/viewer_role_test.rb`).

## 0.3.3

What an update needs: `./update.sh 0.3.3`. No migration, no change to
`.env` or nginx. The router's configuration changes (the console's
profiles, below): the update's setup writes it from the registry and
restarts the router on it, as Apply does. docs/install.md, "From 0.3.2
to 0.3.3".

- A room's game host has a label of its own in the graph. The host joins
  every room and keeps its permanent tables with one certificate (`games`),
  so the graph had two nodes `games`, one in a room's frame and one outside,
  and nothing told them apart. A node in a room's frame whose ID is one of
  `ASTERISM_ROOM_HOSTS` is now labelled `<ID> (room <slot>)`, such as
  `games (room 05)` (data `room_host` in the graph; the console cannot read
  the profiles in a room, so the label is the console's own). The same ID
  outside the rooms and every other node keep their labels: a profile's
  name before the ID, the browsers' IDs, "(this console)".
- The permanent tables' host (asterism-games 0.7.1) gives its profile the
  name `permanent tables`, which the graph shows as `permanent tables
  (games)`.
- The console reads the nodes' profiles through the cloud router again.
  A key expression's `**` does not match a chunk that starts with `@`, and
  the console's own row (made by `bin/asterism setup`) has `asterism/**`
  only, so the router let neither the console's query on
  `asterism/<node>/@profile` nor the profiles' puts through: the graph
  showed the IDs without the names, marks and icons of the profiles (the
  console's own is drawn without the network). The router's configuration
  now gives the console's certificate a rule of its own for
  `asterism/*/@profile` (`console__profiles_in`: its query and
  subscription; `console__profiles_out`: the replies and the puts to it).
  It reads the profiles and writes none; no other subject gets the rule.
  The registry's rows are not changed (no migration): the rule comes from
  the code, so the update's setup writes it and restarts the router.

## 0.3.2

What an update needs: `./update.sh 0.3.2`. No migration, no change to
`.env`, nginx or the router's configuration. docs/install.md, "From 0.3.1
to 0.3.2".

- zenohd 1.10.1 can get stuck: while it answers a query on its admin space
  (the token table, the linkstate, which the bridge reads every 2 seconds)
  it holds a read lock on its routing tables and takes it again to send
  the reply; when a connection, a declaration or a disconnection waits for
  the write lock in between, neither goes on. From then on it takes no new
  session, the sessions it has drop as their lease runs out, and it does
  not recover by itself. The fault is in zenohd (a fix is under way); until
  a fixed zenohd is in the image, the console restarts it.
- The router watch (`Bridge::RouterWatch`, a thread of the bridge): every
  `ASTERISM_RELAY_WATCH_EVERY` seconds (30) it opens a brand-new session to
  the router with the console's certificate (a session the bridge already
  has would not notice), allowing `ASTERISM_RELAY_WATCH_TIMEOUT` seconds
  (10), and closes it. After `ASTERISM_RELAY_WATCH_FAILS` failures in a row
  (2) it asks for the router's restart as Apply does (`restart.request`,
  `bin/relay_restart_request`): a stuck router is restarted some 50 to 80
  seconds after it stops. Nothing is counted for
  `ASTERISM_RELAY_WATCH_GRACE` seconds (60) after any restart request (an
  apply's or its own) or while an apply runs; when its restarts do not help,
  each next one waits twice as long (up to 30 minutes) until a check
  passes. `ASTERISM_RELAY_WATCH_EVERY=0` turns it off; it runs only where
  the console writes the router's configuration.
- The probe sessions carry an ID the watch chose, and the graph leaves them
  out: no node, no session, the same counts as before.
- The bridge logs each failed check and each restart with its reason
  (`bridge: router watch: ...`); Admin > Relay shows the last automatic
  restart, its time and reason (`router_watch.json` next to the router's
  generated configuration).
- The compose file gives the bridge the `generated` volume (read-write) and
  the restart settings Apply uses.

## 0.3.1

What an update needs: `./update.sh 0.3.1`, and removing a
`WS_DOOR_ROOM_LEGACY` line from `.env` if there is one. A migration (going
back needs the update's backup). docs/install.md, "From 0.3.0 to 0.3.1".

- The rooms' certificates are out of the relay registry: the registry
  lists only the rows an admin registered. The seats' certificates
  (`room-NN-sMM`) are the rooms' own, kept where they were (the `rooms`
  volume's `certs/`, `Relay::RoomCerts`), and the router's ACL takes the
  seats from the settings (`ASTERISM_ROOM_SLOTS`, `ASTERISM_ROOM_SEATS`)
  and the certificates there. The migration removes the room rows and
  their ledger entries; the seats' certificates are kept, not issued again.
  A registry row cannot take a room certificate's name.
- No certificate of a slot's own any more (`room-NN`, its `.tar`): setup
  removes their files, and the ACL has no rules for them. `WS_DOOR_ROOM_LEGACY`
  and the door's way in for the pages from before the seats are gone: such
  a page is closed with 4426. A slot without seats in the router's
  configuration lets nobody in (503) and takes no room.
- The rooms' page has "Slots and seats": the slots, the seats per slot,
  the seats' certificates (good, the first to end), how many the router
  lets in, the rooms and seats in use; each room shows its seats taken.
- `bin/asterism room-seat <slot> <seat>` writes a seat's certificate as a
  credentials `.tar`, for an admin's test in a room from CRuby
  (docs/rooms.md, "An admin in a room").
- `ASTERISM_ROOM_SEATS` is 1..99 (0 no longer means "the slot's
  certificate"; `ASTERISM_ROOM_SLOTS=0` turns the rooms off).

## 0.3.0

What an update needs: the game host first (asterism-games 0.5.0, when
there is one), then four lines in `.env` (`ASTERISM_ROOM_SEATS`,
`ASTERISM_ROOM_HOSTS`, `WS_DOOR_SEAT_IDLE`, `WS_DOOR_ROOM_LEGACY`; set the
last to 1 while the published browser build is older than the seats), the
new `location = /room/seat` in nginx, and `./update.sh 0.3.0` (it makes the
seats' certificates and restarts the router on them). No migration.
docs/install.md, "From 0.2.3 to 0.3.0".

- Seats in the rooms (docs/rooms.md "Seats"): 16 certificates per slot
  (`room-NN-sMM`, made by setup); the door gives each page a seat from its
  secret (`POST /room/seat`, the secret in the body and in the WebSocket's
  first message, never in a URL, a header or a log; the door keeps only its
  SHA-256) and connects with the seat's certificate. The router's ACL lets
  a seat write only under its node ID (`wasm-<slot><seat>`, `@profile`
  included) and call only as itself (two subjects per certificate). The
  same secret gets the same seat until the room is over; a seat nobody was
  on for 30 minutes may go to a new page when all are taken; 409 when
  full; a room that is over loses its seats.
- Game hosts in the rooms (`ASTERISM_ROOM_HOSTS`, `games`): the host's own
  row gets the rooms' tables (`room/*/asterism/games$*`), and nobody else in
  a room may write there or call under the host's names; the slot
  certificates get denies on the hosts' and the seats' names.
- `rooms.json` says, per open room, how many seats the router's
  configuration lets in, and the seats' node prefix and the hosts (a game
  host reads them). It is written again on every apply.
- The registry's list shows the seats as one line; the apply pages count
  them per slot; the graph leaves them out of the registry.
- A WebSocket the door refuses after 101 (4403, 4408, 4426, 1013) is
  closed only after what the page had already sent is read: closing with
  unread bytes reset the connection, and nginx logged the reset with the
  request line, the room's key in it.
- `WS_DOOR_ROOM_LEGACY=1` lets a page from before the seats into a room
  with seats, with the slot's certificate (the slot's certificate is kept
  for that and for an admin's tests).

## 0.2.3

What an update needs: nothing beyond `./update.sh 0.2.3`. No migration,
no change to `.env`, nginx or the router's configuration.

- A game host's permanent tables (asterism-games 0.4.0): the rooms' page
  shows them under the game host's line (the host's node, whether its
  process is up or waits for its certificate, each table's state and
  counts). The tables themselves need no code in the console: two roles
  (`games-host` for the host's row, `games` for the boards and the
  browsers) and a row, docs/rooms.md "A game host's permanent tables", with
  a test that asks the ACL what those roles allow and keep closed.

## 0.2.2

What an update needs: nothing beyond `./update.sh 0.2.2`; add
`ASTERISM_ROOM_APPS` to `.env` for the choice of apps (env.example). No
migration, no change to nginx or the router's configuration.

- The door (rooms): a browser's message of exactly 127 bytes was read as
  if a 64-bit length followed, and the connection was cut ("a ...-byte
  frame" in the door's log). The 7-bit length now decides alone. The
  mahjong table's calls hit it within a minute of play.
- The rooms' page offers the apps a room's link opens as a choice
  (`ASTERISM_ROOM_APPS`, "Label=/path,...", then the roles' browser apps),
  with "Or another app" for any other path.
- `rooms.json` says what each open room's link opens (`"app"`): a game
  host next to the console (asterism-games) serves tables in the rooms that
  open its table (docs/rooms.md, "A room's host").
- A game host on the rooms' page (`ASTERISM_GAMES_STATUS_URL`): whether it
  answers, its rooms with tables and each table's state and counts, a
  "Tables" column in the list of rooms and on a room's page.
- Backups: `ASTERISM_BACKUP_EXTRA` ("name=/dir,...") adds another
  service's directory to the daily backup under `extra/<name>/` (listed in
  the manifest; a restore leaves it alone). `deploy/vps/docker-compose.games.yml`
  sets it, and the status URL, for a game host next to the console
  (docs/install.md section 12, "A game host").
- `deploy/local/rehearse`: `GAMES=1` adds that file to the rehearsal.

## 0.2.1

What an update needs: set `CONSOLE_TIME_ZONE` in `.env` if the pages
should not show UTC (e.g. `CONSOLE_TIME_ZONE=Asia/Tokyo`). No migration.
The cloud router's ACL changes (when there are room slots): update with
0.2.1's `update.sh`, which restarts the router on the new configuration
itself (`git show v0.2.1:deploy/vps/update.sh > /tmp/asterism-update.sh`,
then `sh /tmp/asterism-update.sh -C "$PWD" 0.2.1`, docs/install.md
section 20); with 0.2.0's script, Apply once after the update.

- Rooms in the graph (docs/rooms.md): an admin sees each open room as a
  frame (its name, slot and end) holding the nodes in it (browser pages,
  `wasm-xxxxxx`) with their apps and objects, joined to the router by
  their sessions like other clients. A layer "Rooms", on by default for
  admins. The objects in a room have no call form. A user who is not an
  admin never receives the rooms: the graph's diffs go on two streams,
  and the page's whole graph leaves them out. Recordings (admins only)
  keep them. A room's pages now count as connected for "Apply when nobody
  is connected" (before, their sessions carried nothing the console could
  see), and a room's node is never taken for a registered name.
- The cloud router's ACL lets the console's certificate watch the rooms
  (when there are room slots): the liveliness watch and liveliness
  queries on `room/*/asterism/**` and their answers, nothing else (no put,
  subscription, queryable, query or token in a room). Checked against
  zenohd 1.10.1.
- `CONSOLE_TIME_ZONE` (any Rails or IANA name, UTC unless set): the
  server's pages (`config.time_zone`) and the browser's times (graph
  details, timelines, logs, plots, recordings) are in it; a time shown
  alone carries the zone's name. Setup checks it.
- `bin/asterism setup --from-update` (what `update.sh` runs now): when it
  writes the cloud router a new configuration it also restarts the router
  on it, as Apply does, so after an update the router runs the registry.
  Its last lines, and `update.sh`'s, say so: Apply is needed only after
  changing the registry later. A first setup says that the router starts
  on the configuration it wrote.

## 0.2.0

- Roles let advanced pub/sub's history through: a zenohd ACL's `**` does
  not reach keys with an `@adv` chunk, so the role form's "Fill in", the
  seeded "match" role and a migration for existing roles add
  `asterism/${node}/<app>/**/@adv/**` (read and write) and
  `asterism/*/<app>/**/@adv/**` (read, ask) next to each app's plain lines.
  Apply once after updating so the router gets them.

Rooms (G2, docs/rooms.md): time-limited key spaces that anyone with a
room's link joins from a browser, without an account.

- Admin > Rooms: make a room (name, the app its link opens, hours: 3
  unless said, at most 24; connections at once: at most 16), see its link
  once, make another link, see its connections, close it. A room takes one
  of `ASTERISM_ROOM_SLOTS` (8) room slots, whose certificates (`room-01`
  ...) and ACL (`room/<slot>/**` and `room/<slot>/**/@adv/**`) are made
  once, so making and closing rooms restarts nothing.
- The rooms' keys are signed (Ed25519) by the signer, with a key that stays
  in its volume (`POST /room-token`, `GET`/`POST /room-keys`); the console
  keeps no copy of a key.
- The door (`bin/ws_door`) has a rooms' listener (7452): it checks a room's
  key (signature, end, the room still on its slot, not closed) before it
  connects to zenohd, then connects with the room slot's certificate over
  mutual TLS and moves the WebSocket's batches to TLS framing. It limits
  connections (48 in all, 16 per room), message size and keys that do not
  check per address, cuts a room's connections when it ends or is closed,
  and answers its counts on 7453 for the console.
- The router's `max_sessions` default is 96 (was 64).
- Updating (docs/install.md, section 20): new `.env` lines, the rooms'
  parts of the nginx example (`location = /room`, the `asterism_room` and
  `asterism_room_conn` zones, the `asterism_room_door` upstream), the
  setup (it makes the slots and the signing key) and one Apply.
- `deploy/vps/update.sh`: the restart line of the checks no longer prints
  the unit's name twice ("…(the unit starts the stack)docker-compose-service@…").

## 0.1.4

- Issuing a certificate on a peer's page says what comes next without a
  reload (which would lose the key the page holds): the "Changes not yet
  applied to the cloud router" banner appears in place of "The cloud
  router runs this registry.", the result says "Saved? Next: apply" with
  the "Review and apply" button (or that there is nothing to apply when
  the cloud router already lets the peer in), and the ACL badge and the
  ledger show the new certificate. The issuing answer carries these parts,
  rendered by the console.
- A peer without a valid certificate says the next step at the top of its
  Certificates: "No certificate yet: issue one below; it joins the ACL when
  you apply." (or that its certificates expired or were revoked, or that a
  disabled peer must be enabled first).
- Apply (Review and apply): one form with the choice of when (now, when
  nobody is connected, at a time) and one button that says what it does.
  The time is asked for only when "at a time" is chosen (going to the time
  field chooses it); before, "at a time" was a form of its own whose
  large button stood out from the other two, and pressing it without a
  time asked for one. "Now" still asks for a confirmation; the console checks the time
  for "at a time" only, as before.
- `deploy/vps/update.sh`: with a systemd unit, the restart is the unit's
  alone. 0.1.3 also ran `docker compose up -d` right after `systemctl
  restart`, which raced the unit's own `docker compose up` for the
  containers' names ("container name ... is already in use") and failed the
  update after everything else had been done (the stack was up under the
  unit).
- Updating from 0.1.3: `./update.sh 0.1.4` (docs/install.md, "Updating");
  with a systemd unit, the `update.sh` of 0.1.3 runs into the race above
  at its end, so take the new one first (`git fetch --tags`, `git show
  v0.1.4:deploy/vps/update.sh > /tmp/asterism-update.sh`,
  `sh /tmp/asterism-update.sh -C <deploy/vps> 0.1.4`, with `--sudo` / `-f`
  as your server needs). No migration; the compose file and `.env` are as
  in 0.1.3 apart from the version.

## 0.1.3

- Backups of the console's databases without anyone doing anything: a new
  service, `backup`, copies them once a day (`ASTERISM_BACKUP_HOUR`,
  default 3, UTC unless `TZ` is set) into a new volume, `backups`, and
  keeps the newest `ASTERISM_BACKUP_KEEP` (default 7). Each backup is one
  `.tar.gz` with a consistent copy of every database (SQLite's
  `VACUUM INTO`, safe while the console runs) and a manifest (the console's
  version, the time, the migration). When a backup fails, or none was made
  for two days, Admin > Relay and Users show a warning; Users shows the
  last backup.
- `bin/asterism backup`, `bin/asterism backups` and
  `bin/asterism restore <name>`. A restore refuses while the console, the
  bridge or a backup uses the databases (they hold a lock file in
  `storage/` now) and says what to stop; it checks the backup's version and
  migration against the console's (docs/install.md, "Restoring").
- `deploy/vps/update.sh <version>`: an update in one command on the server
  (plain sh): a backup first, the tag, `CONSOLE_VERSION` in `.env`, pull,
  `bin/asterism setup`, the restart (through a systemd unit when there is
  one), a check that the new containers run and nothing old is left, and
  the command that goes back (`update.sh <old version> --restore <the
  backup it took>`). `--dry-run` prints the steps; `--sudo`, `-f` (a
  compose file that includes this one), `--unit` (docs/install.md,
  "Updating").
- The CA is still backed up once, by hand, after the first setup (it never
  changes); the daily backups do not include it.
- Updating from 0.1.2 or earlier: 0.1.2 has no `update.sh`; take it from
  the new tag (`git fetch --tags`, `git show v0.1.3:deploy/vps/update.sh >
  /tmp/asterism-update.sh`, `sh /tmp/asterism-update.sh -C <deploy/vps> 0.1.3`,
  with `--sudo` / `-f` as your server needs). It takes the first backup
  with the 0.1.3 image. No migration. The compose file has a sixth service
  (`backup`) and a new volume (`backups`); add `ASTERISM_BACKUP_HOUR` and
  `ASTERISM_BACKUP_KEEP` to `.env` if the defaults (3 o'clock UTC, 7) do not
  suit you. Going back to 0.1.2 removes the `backup` container and keeps
  the `backups` volume.

## 0.1.2

- Every link the console gives a browser names the node: the pass and the
  node ID from the user's handle (`wasm-<handle>`), and the app when one is
  chosen. "Make a pass" now makes a pass for that node and shows its link
  in the same form as "Open the browser build" (the app empty); before, it
  carried the pass alone and the page joined under an ID of its own. A
  user without a handle is asked to choose one before any pass is made.
  `ASTERISM_BROWSER_PAGE` without `{node}` is not used, and
  `bin/asterism setup` stops on it (docs/g1_5.md, "Every link names the
  node").
- Easier to read: larger type (16 px body, 14 px hints, tables and code)
  with matching headings, spacing and buttons, on every page.
- The menu is grouped by role: Watch (Graph, Plots, Logs, Call log,
  Recordings), Play ("Open the browser build" when the user can, Browser
  passes), Admin (Relay, Call permissions, Users; admins only, in their own
  tint), then the account (the handle, or the email address's first part)
  and Sign out, on the title's row from about 1200 px up; the groups are
  parted by thin lines, the current page is marked. At phone width they
  fold behind a "Menu" button, with the group names. The graph's legend
  keeps its small type.
- Relay: Apply is no longer a tab (Registry and Roles are). While the
  registry differs from the file the cloud router runs with, both pages show
  a banner whose "Review and apply" opens the confirmation (now, when nobody
  is connected, or at a time, as before); the history of applies is linked
  from there. The old addresses still work.
- Relay roles: an "App name" helper with "Fill in" fills the four templates
  with the usual pattern for one app and suggests a name and a description
  (only empty fields, unless overwriting is confirmed); each template field
  says what it allows and what `${node}`, `*`, `**` and `@` mean. The
  descriptions are shown in the roles list and next to the roles a registry
  row picks. The example role "match" gets a description when it has none
  (a migration for existing consoles, the seed for new ones).
- The graph page: the watched keys moved to a panel under the graph and
  Details, one row per key (key, latest value, time, Stop; a click on the
  value shows it in full with the recent samples). The panel's height and
  the Details column's width can be dragged, the panel collapsed to one
  line; this browser remembers them.
- Updating from 0.1.1: set `CONSOLE_VERSION=0.1.2` in `.env`, pull and
  restart (docs/install.md, "Updating"). One migration (the description of
  the role "match", only when it has none). Check that
  `ASTERISM_BROWSER_PAGE` has `{node}` (as in `env.example`), or there are
  no links and no button. Users who open browser pages need a handle
  (Account > Handle). Serve a browser build that refuses a pass without a
  node (fmruby-core after 2026-10-14); an older one still opens a hand-made
  pass-only link under an ID of its own.

## 0.1.1

- The asterism gem 0.7.1 (with asterism-zenoh 0.4.1) in the image: the
  bridge keeps its connection across a router restart (an apply, an update,
  a dropped line) instead of reconnecting from scratch.
- Updating from 0.1.0: set `CONSOLE_VERSION=0.1.1` in `.env`, pull and
  restart (docs/install.md, "Updating"). No migration.

## 0.1.0

The first version installable by anyone on their own server
(docs/install.md, design in docs/o1.md).

- Published image for amd64 and arm64, built and pushed by
  `.github/workflows/image.yml` when a tag `v<VERSION>` is pushed. The
  compose file pulls `${CONSOLE_IMAGE}:${CONSOLE_VERSION}`;
  `docker-compose.build.yml` builds it on the server instead.
- `bin/asterism setup`: the first setup in one command (settings check,
  databases, the CA in the signer, the example role, the first admin, the
  server's own certificates, the router's configuration); idempotent.
  `bin/asterism version`.
- The signer starts without a CA and makes one when the setup asks
  (`POST /init`, once).
- `ASTERISM_ENROLLMENT=admin`: how people get in (the only mode for now).
- The certificate page saves everything as one file, "Save all (.tar)",
  made in the browser: the key (0600), the certificate, the CA, an example
  configuration (a home router's, which runs as it is, or a client's) and
  `asterism.json` (name, kind, router, until, the console). CRuby connects
  with that file alone (the asterism gem's `credentials:`).
- Nothing assumes one particular network: no default page for passes
  (`ASTERISM_STUDIO_URL` is no longer read; `ASTERISM_BROWSER_PAGE`), no
  node kinds guessed from names, generic defaults for the router's restart
  (`bin/relay_restart_request`) and name (`zenohd-cloud`), and the web
  server, the firewall and systemd as examples (nginx, Caddy).
- The pass check also reads `X-Forwarded-Uri` (Caddy's `forward_auth`).

Updating a deployment made before 0.1.0: docs/install.md, "Updating from
an earlier deployment".
