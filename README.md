# license-renewal-window

People dating a license renewal.

The end date is after the start, and both dates appear in the note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/license-renewal-window
```

Manual:

```bash
cp -r skills/license-renewal-window ~/.claude/skills/license-renewal-window
```

## Command

```bash
python skills/license-renewal-window/scripts/check.py check skills/license-renewal-window/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
