# Flag 5 — Predictable login cookie

## Hint

> The cookie allows you to stay signed in. Can you figure out how they work so you can sign in to user with ID 1?

## What I did

1. I signed in to my CTF account.
2. I opened Developer Tools and inspected the site's cookies (or inspected the login response in the Network panel).
3. I found a cookie named `id` whose value was a 32-character hexadecimal string.
4. I compared the value with the MD5 hash of my numeric user ID and recognized the pattern: the cookie was `MD5(user_id)`.
5. The hint identified the target account as user ID `1`. The MD5 digest of the text `1` is:

   `c4ca4238a0b923820dcc509a6f75849b`

6. In the CTF instance, I replaced the cookie value with the digest for ID 1 and refreshed the application. The application treated the session as that account and revealed the flag.

## What this shows

**Security issue:** predictable / forgeable authentication cookie and broken session management.

MD5 is a hash function, not encryption. More importantly, a hash of a public, predictable user ID is not a secure session token. Anyone who can calculate the same value can impersonate that ID if the server trusts it as authentication.

## How to prevent it

- Generate cryptographically random session identifiers.
- Keep session-to-user mapping on the server.
- Use secure cookie attributes: `HttpOnly`, `Secure`, and an appropriate `SameSite` setting.
- Rotate sessions after login and privilege changes.
- Do not use a user ID or its plain hash as an authentication credential.

## Learning note

The example digest is a public test value, not a captured flag or a real account secret.
