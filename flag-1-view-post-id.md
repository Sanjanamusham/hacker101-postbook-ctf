# Flag 1 — Viewing another post by changing its ID

## Hint

> Try viewing your own post and then see if you can change the ID.

## What I did

1. I created or opened a post that I was allowed to view.
2. I looked at the URL and noticed the `id` parameter, for example `index.php?page=view.php&id=4`.
3. In my own CTF instance, I changed the numeric post ID to another post ID.
4. The application displayed a post that belonged to a different account and revealed the challenge flag.

The exact post IDs can differ between instances. The important observation is that the application accepted a changed object ID without properly checking whether the logged-in user was allowed to read that post.

## What this shows

**Security issue:** insecure direct object reference (IDOR), also described as broken object-level authorization (BOLA).

An ID in a URL is only a reference to an object. It is not proof that the current user has permission to access that object.

## How to prevent it

- Check the logged-in user's permission on every post request.
- Apply authorization on the server, not only in the page interface.
- Test access using two separate accounts.

## Learning note

Changing an ID is a test, not automatically a vulnerability. It becomes a vulnerability when the server returns data the user is not authorized to see.
