# Flag 6 — Hashed ID in the delete action

## Hint

> Deleting a post seems to take an ID that is not a number. Can you figure out what it is?

## What I did

1. I used the delete link for a post in my own CTF account and inspected its URL or the HTTP request in Developer Tools / Burp Suite.
2. Instead of a normal numeric post ID, the delete action contained a 32-character hexadecimal value.
3. I compared that value with MD5 digests of numeric post IDs and identified the pattern: the delete endpoint used `MD5(post_id)`.
4. For example, `MD5("2")` is `c81e728d9d4c2f636f067f89cc14862c`. The exact target post ID depends on the post in the active CTF instance.
5. In the authorized challenge instance, I changed the delete target to a post owned by another account, using the corresponding MD5 value.
6. The application performed the unauthorized deletion and returned the flag.

## What this shows

**Security issue:** broken object-level authorization on a delete operation.

Hashing an identifier does not make it secret or prove permission. Small numeric IDs are easy to test, and MD5 is deterministic: the same input always produces the same output.

## How to prevent it

- Check the current user's permission to delete the specific post on the server.
- Do not treat an encoded or hashed ID as an authorization control.
- Use unpredictable identifiers only as defense in depth, never instead of access checks.
- Record and review deletion events.

## Important distinction

The hash format is a clue about how the endpoint represents the post ID. The real security failure is that the server did not enforce post ownership before deleting the object.
