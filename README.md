# IDOR-
Access Control & Privilege Escalation — Spicy Summary
Access Control

Controls who can do what after login.
If broken → critical bug.

Privilege Escalation

Vertical → user becomes admin

Horizontal → access other users

Horizontal → Vertical → hijack admin account

Vertical Bugs (Role Abuse)

Open admin URLs (/admin)

Hidden admin URLs ≠ secure

Role in:

Cookie

URL (?admin=true)

Method bypass (POST → GET)

Header bypass (X-Original-URL)

Horizontal Bugs (IDOR)

Change IDs:

/profile?id=123 → 124


UUIDs still fail if leaked

Redirects can still leak data

Sneaky Bypasses

Case change (/ADMIN)

Trailing slash (/admin/)

Extra extension (.json)

Fake Referer

Skip steps in workflows
