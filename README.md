# redis-no-flushall

People writing a script that must not wipe Redis.

The script does not contain flushall.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/redis-no-flushall
```

Manual:

```bash
cp -r skills/redis-no-flushall ~/.claude/skills/redis-no-flushall
```

## Command

```bash
python skills/redis-no-flushall/scripts/check.py check skills/redis-no-flushall/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
