# budget-envelope

People checking a week of spending against envelopes.

Every spend is in a known envelope. No category total passes its cap.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/budget-envelope
```

Manual:

```bash
cp -r skills/budget-envelope ~/.claude/skills/budget-envelope
```

## Command

```bash
python skills/budget-envelope/scripts/check.py check skills/budget-envelope/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
