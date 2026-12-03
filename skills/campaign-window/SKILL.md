---
name: campaign-window
description: "The end date is after the start, and both dates appear in the note. Use when writing the dates for this window."
license: MIT
---

# Campaign window

The end date is after the start, and both dates appear in the note.

This is for People dating a campaign. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the start, the end, and a note that contains both dates.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "start": "2026-04-01",
  "end": "2026-04-30",
  "note": "The campaign runs 2026-04-01 to 2026-04-30."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the window.

Ask: Ship it, or change it?
