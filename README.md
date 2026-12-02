# health-path-quote

People pointing a probe at the path the service exposes.

The path is copied from the service note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/health-path-quote
```

Manual:

```bash
cp -r skills/health-path-quote ~/.claude/skills/health-path-quote
```

## Command

```bash
python skills/health-path-quote/scripts/check.py check skills/health-path-quote/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
