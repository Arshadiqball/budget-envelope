---
name: budget-envelope
description: "Each category has a cap, and spending in that category cannot pass the cap. Use when reviewing a budget, envelopes, or a week of spend."
license: MIT
---

# Budget envelope

Every spend is in a known envelope. No category total passes its cap.

This is for People checking a week of spending against envelopes. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

List the envelopes and the spends.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "envelopes": [
    {
      "category": "food",
      "cap": 80
    },
    {
      "category": "transit",
      "cap": 30
    }
  ],
  "spends": [
    {
      "category": "food",
      "amount": 40
    },
    {
      "category": "transit",
      "amount": 12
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

Show any category that would fail. Do not move the cap to make it pass.

Ask: Ship it, or change it?
