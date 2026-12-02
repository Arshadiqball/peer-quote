# peer-quote

Students giving feedback that says good job.

At least two comments. Each quote is copied from the draft. Good job alone is banned.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/peer-quote
```

Manual:

```bash
cp -r skills/peer-quote ~/.claude/skills/peer-quote
```

## Command

```bash
python skills/peer-quote/scripts/check.py check skills/peer-quote/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
