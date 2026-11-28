# Flag 3 — Finding the hidden post (189 × 5)

## Hint

> 189 * 5

## What I did

1. I treated the hint as a multiplication problem.
2. I calculated `189 × 5 = 945`.
3. I used the result as the post ID in the Postbook view URL: `index.php?page=view.php&id=945`.
4. The application displayed a hidden post containing the flag.

## What does 189 mean?

189 is simply the first number supplied in the challenge hint. The number 5 is the multiplier supplied in the same hint. They are not values that I extracted from a cookie or discovered in the page source. Multiplying them gives the target post ID, 945.

## What this shows

This clue is primarily hidden-resource discovery. It also reinforces an important security lesson: knowing or guessing an object ID must not grant access to it.

## How to prevent unauthorized access

The application must check whether the current user is allowed to read a post, even when the user knows its exact ID.
