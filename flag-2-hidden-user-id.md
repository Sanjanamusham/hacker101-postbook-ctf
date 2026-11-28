# Flag 2 — Hidden user ID in the create-post form

## Hint

> You should definitely use "Inspect Element" on the form when creating a new post.

## What I did

1. I opened the form used to create a post.
2. I inspected the form in browser Developer Tools.
3. I found a hidden form field named `user_id`.
4. I noticed that the browser was sending an account ID along with the post data.
5. In the CTF instance, I changed that submitted value to the target account ID and submitted the form.
6. The application accepted the client-supplied owner value and revealed the flag.

A hidden field is still sent by the browser. It is not secret and a user can change it.

## What this shows

**Security issue:** client-side parameter tampering and broken access control.

The server trusted a value supplied by the browser to decide who owned the new post.

## How to prevent it

- Take the owner ID from the authenticated server-side session.
- Ignore or reject client-supplied ownership fields.
- Check authorization before creating or changing an object.

## Learning note

Use this test only in the intentionally vulnerable Hacker101 CTF instance.
