# Rules for Claude in this repository

This repository was started fresh on 22 December 2026, so its history is short on
purpose. A copy cloned before that date has a different history. Don't merge, push or
force-push from it: delete that copy and clone again.

This repository is **public**. Anything pushed here can be read by anyone, and it stays
in the history even after the file is deleted.

- Never push server code (`worker.js` or any copy of it), trading bridge scripts,
  passwords, keys or customer data. Not for a minute, and not to hand a file to the
  owner or to another session. Give the owner the file directly instead.
- Do not describe a security weakness here (code comments, commit messages, pull
  requests, release notes) before its fix is live.
- Only the published app belongs here: the app itself, its guides and lessons, and the
  scripts that build it.

## Making a release

`simple/` is generated, so never edit it by hand. Change `index.html` or `app.js`, then:

    python3 release_bump.py . <next number> "<note for customers>"
    python3 make_simple.py . simple

Installed copies update themselves once the release is on `main`.
