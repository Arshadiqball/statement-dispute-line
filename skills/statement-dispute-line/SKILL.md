---
name: statement-dispute-line
description: "Checks a card dispute against that one statement line. Use when disputing a charge with a bank."
license: MIT
---

# Statement line dispute

The merchant, date, and amount are copied from the statement line.

This is for People disputing one line on a card statement. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Harbor Market card charge 64 on 2026-02-09.",
  "anchor": "card charge",
  "fact": "Harbor Market",
  "draft": "Please review the Harbor Market card charge of 64 on 2026-02-09. I did not make it."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
