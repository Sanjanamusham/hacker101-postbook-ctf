# Flag 4 — Editing another user's post

## Hint

> You can edit your own posts, what about someone else's?

## What I did

1. I opened one of my own posts and selected its edit option.
2. I inspected the edit page URL and the request sent when saving changes.
3. I identified the post ID used by the edit function.
4. In the CTF instance, I changed the target post ID to a post owned by another account.
5. The application allowed the edit operation and displayed the flag.

The important part is the server's response to the edit request. Merely seeing an edit link or changing text in the browser does not prove that an unauthorized edit succeeded.

## What this shows

**Security issue:** IDOR / broken object-level authorization on an update operation.

The application did not correctly verify that the logged-in user owned the post or had permission to edit it.

## How to prevent it

- Check ownership or an explicit editor permission on every update request.
- Do not rely on hidden fields, disabled buttons, or unguessable-looking IDs.
- Log and monitor unauthorized update attempts.
