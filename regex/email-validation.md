---
layout: page
title: Email Validation
permalink: /regex/email-validation/
parent: Regular Expressions
nav_order: 1
---

# Email Validation

Difficulty: Beginner

## Objective

Validate a basic email address using regex.

## Pattern

`^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$`

## Valid examples

- user@gmail.com
- john.doe@example.org

## Invalid examples

- user@
- @gmail.com
- user@gmail

## Explanation

| Pattern | Meaning |
|---|---|
| `^` | Start of string |
| `+` | One or more |
| `@` | At symbol |
| `\.` | Literal dot |
| `{2,}` | At least two characters |
| `$` | End of string |

## Related concepts

- Character classes
- Quantifiers
- Anchors