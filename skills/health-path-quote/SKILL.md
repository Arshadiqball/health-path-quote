---
name: health-path-quote
description: "Checks that the probe path is copied from the service note. Use when writing a health check."
license: MIT
---

# Health path

The path is copied from the service note.

This is for People pointing a probe at the path the service exposes. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "page": "The probe calls /healthz on port 8080.",
  "line": "/healthz",
  "anchor": "probe",
  "draft": "The probe calls /healthz."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
