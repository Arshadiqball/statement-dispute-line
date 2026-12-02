# statement-dispute-line

People disputing one line on a card statement.

The merchant, date, and amount are copied from the statement line.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/statement-dispute-line
```

Manual:

```bash
cp -r skills/statement-dispute-line ~/.claude/skills/statement-dispute-line
```

## Command

```bash
python skills/statement-dispute-line/scripts/check.py check skills/statement-dispute-line/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
