# Flag 0 — Weak credentials

## Hint

> The person with username "user" has a very easy password...

## What I did

1. I read the hint and focused on the account named `user`.
2. I tried a common password in the challenge login form.
3. The challenge accepted the credentials `user / password` and displayed a flag.

## What this shows

The account used a weak, easy-to-guess password. An attacker may gain access when users choose common passwords.

**Security issue:** weak authentication / weak password.

## How to prevent it

- Require long, unique passwords.
- Block commonly used and known-compromised passwords.
- Add rate limiting and monitoring for repeated failed logins.
- Offer multi-factor authentication.

## Learning note

This was a controlled test on the Hacker101 Postbook training application. Never try guessed passwords on accounts or websites without permission.
