# Hacker101 CTF — Postbook

A beginner-friendly study write-up for the **Postbook** web security challenge on Hacker101 CTF.

This repository explains the seven challenge objectives in simple English, the checks used to understand the application, the security mistakes demonstrated, and ways developers can prevent them.

> **Lab scope:** These techniques are documented for the intentionally vulnerable Hacker101 Postbook CTF instance only. Do not test them against websites or accounts without permission.

## What I learned

- Weak password choices can make accounts easy to access.
- Changing an object ID can expose another user's content when authorization is missing.
- Hidden form fields are still controlled by the browser and must not be trusted.
- A clue can point to a predictable resource identifier.
- Edit and delete actions need server-side ownership checks.
- A predictable hash of a user ID is not a secure session token.

## Challenge overview

| Challenge hint | What to investigate | Main lesson |
|---|---|---|
| Flag 0: the `user` account has an easy password | Login security | Use unique, strong passwords and rate limiting |
| Flag 1: view your post, then change the ID | Post viewing | Check authorization for every requested post |
| Flag 2: inspect the new-post form | Hidden `user_id` field | Never trust client-side ownership values |
| Flag 3: `189 * 5` | Post identifier `945` | Predictable IDs are not authorization |
| Flag 4: edit someone else's post | Edit endpoint | Verify the post owner on the server |
| Flag 5: understand the login cookie for user ID 1 | Session handling | Use random, server-managed session IDs |
| Flag 6: delete uses a non-numeric ID | Delete endpoint and MD5 identifier | Hashing an ID does not enforce permission |

The flag numbering above follows the challenge's hint labels. Other public write-ups sometimes number findings in the order their authors discovered them, so their numbering can differ.

## Repository guide

- [Flag 0 — Weak credentials](flag-0-weak-credentials.md)
- [Flag 1 — Viewing another user's post](flag-1-view-post-id.md)
- [Flag 2 — Hidden user ID in a form](flag-2-hidden-user-id.md)
- [Flag 3 — Finding the post at ID 945](flag-3-hidden-post-945.md)
- [Flag 4 — Editing another user's post](flag-4-edit-authorization.md)
- [Flag 5 — Predictable login cookie](flag-5-cookie-manipulation.md)
- [Flag 6 — Hashed ID in delete action](flag-6-delete-hash.md)
- [References and image credits](references.md)

## Simple access-control picture

```mermaid
flowchart TD
    A[User sends a request] --> B[Server receives object ID and action]
    B --> C{Is the user allowed to do this action on this object?}
    C -->|Yes| D[Perform the action]
    C -->|No| E[Reject the request]
```

The key lesson from Postbook is that the server must make the permission decision. Hiding a link, changing a form field, or making an ID harder to read does not replace authorization checks.

## Tools used

- Browser Developer Tools — inspect page source, form fields, URLs, and cookies.
- Burp Suite (optional) — view and modify HTTP requests in the lab.
- MD5 reference tools or a local hash utility — understand the identifier format used by this challenge. MD5 is discussed here for learning, not recommended for authentication or password storage.

## Evidence and screenshots

I have not included copied screenshots as if they were my own. The diagrams in this repository are original. The references page links to public walkthroughs that contain example screenshots; those images remain the property of their original authors.

No live CTF flag values, session cookies, passwords from a personal account, or instance-specific secrets are stored in this repository.

## Disclaimer

This is an educational write-up of an intentionally vulnerable training application. The examples explain security concepts and defensive lessons. Only reproduce the tests inside your own authorized CTF instance.

