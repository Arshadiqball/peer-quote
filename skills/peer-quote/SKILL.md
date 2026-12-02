---
name: peer-quote
description: "Each comment quotes a span from the draft, and the comment cannot be only good job. Use when writing peer review or margin comments."
license: MIT
---

# Peer review quote

At least two comments. Each quote is copied from the draft. Good job alone is banned.

This is for Students giving feedback that says good job. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the draft. Quote it, then say what to change.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "draft": "The total is typed by hand. The lines disagree.",
  "comments": [
    {
      "quote": "typed by hand",
      "comment": "Say who types it."
    },
    {
      "quote": "The lines disagree",
      "comment": "Show one example pair."
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the quote and the comment.

Ask: Ship it, or change it?
