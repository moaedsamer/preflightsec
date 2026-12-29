# Contributing

Thank you for helping. You do not need to be a security expert: false alarms you ran into, clearer wording and small new checks are all useful.

New here? Pick an issue labelled [enhancement](https://github.com/roggzy/preflightsec/labels/enhancement) and comment that you are working on it.

## Set up

You need Python 3.10 or newer and git. There is nothing else to install.

```
git clone https://github.com/YOUR-USERNAME/preflightsec
cd preflightsec
python -m pip install -e .
python -m unittest discover -s tests
```

## Find your way around

| File | What it does |
| --- | --- |
| `secrets.py` | Recognises API keys |
| `code.py` | Reads source files and dependencies |
| `endpoints.py` | Finds API routes and what each one is missing |
| `web.py` | Scans the live site |
| `platforms.py` | Recognises site builders such as Wix and adapts the advice |
| `rules.py` | Title, severity, impact and fix for each problem |
| `guidance.py` | What exactly is wrong, and how to check the fix |
| `checklist.py` | Groups problems into the topics in the report |

They are all in `src/preflightsec`.

## Recognise a new API key

1. Find the key's format in the provider's own documentation and link it in your pull request.
2. Add one line to `_PATTERNS` in `secrets.py`. Only add keys with a distinctive prefix, because a pattern for "32 random letters" matches everything.
3. Add one made-up example to `KEY_SAMPLES` in `tests/test_preflightsec.py`. Split it in two, as the others are, so GitHub does not mistake it for a real key.

## Add another check

1. If it is a new kind of problem, describe it in `rules.py` and `guidance.py`, and add it to a topic in `checklist.py`. Write for someone who has never done security work.
2. Detect it. Many source code checks are one line in `_LINE_RULES` in `code.py`.
3. Add an example that must be reported and a safe look-alike that must not. False alarms teach people to ignore the report.

## Rules for checks

- Never write, delete or submit data, guess passwords, or send heavy traffic.
- Anything beyond an ordinary page request belongs behind `--active`.
- Never put a full secret or a user's data in a report.
- No runtime dependencies.
- Do not commit real keys, even expired ones.

## Pull requests

Keep each one to a single change. AI tools are welcome, but run the tests and be ready to explain your change. Please be kind and patient with each other.

## Report a vulnerability in preflightsec

Use "Report a vulnerability" on the repository's Security tab. Please do not open a public issue.
