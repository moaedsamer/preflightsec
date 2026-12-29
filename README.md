# Preflightsec

A security check for websites. It scans your live site, your source code, or both, and writes a report in plain language: what is wrong, why it matters, and how to fix it. Each problem comes with a complete prompt for your AI coding assistant: the explanation, the exact code, the fix and how to check it. One button copies a single prompt for the whole report.

> **Only scan sites you own or have written permission to test.** Scanning other people's sites may be illegal.

## Install

You need Python 3.10 or newer. The scanner has no other dependencies.

Download this repository, open a terminal in its folder, and run:

```
python -m pip install .
```

## Use

```
# Your live site
preflightsec https://myapp.com --open

# Your source code
preflightsec --code ./my-project --open

# Everything, including access and injection tests
preflightsec https://myapp.com --code ./my-project --active --open
```

If your terminal cannot find `preflightsec`, use `python -m preflightsec` instead.

## What it looks for

Every report ends with a checklist that gives each of these topics a status.

| Topic | What is checked |
| --- | --- |
| API keys and environment variables | Keys in pages, JavaScript, source code and every git commit; secrets in `NEXT_PUBLIC_` / `VITE_` variables; `.env` files git could upload |
| Authentication, admin routes and permissions | Routes with no login, admin or ownership check; weak token handling; admin pages that open without login* |
| API endpoints | Private-looking data returned without login*, unverified payment webhooks, GraphQL introspection* |
| User input, XSS and injection | Unvalidated request data, raw HTML, SQL, NoSQL and command injection, reflected input*, open redirects* |
| CSRF, CORS and cookies | Disabled protections, unsafe cross-site access, missing cookie flags |
| Database | Missing or open Supabase and Firebase rules, tables readable without login*, public storage buckets, published database ports |
| Passwords | Fast hashes and plain-text comparison |
| Rate limits and spend cap | Login, email and AI routes with no visible limit; AI calls with no maximum length |
| File uploads | No visible size limit or file type check |
| HTTPS and security headers | Certificate, redirect to HTTPS, CSP, HSTS, framing and more |
| Production settings | Debug mode, stack traces, source maps, development servers |
| Exposed files | Downloadable `.env`, `.git`, database and backup files |
| Dependencies | Known vulnerabilities, outdated major versions, unused npm packages |

\* Needs `--active`.

Run `preflightsec --list-rules` for the full list.

## Sites made with a site builder

The scanner recognises live sites hosted by Wix, Shopify, Webflow, Framer and Squarespace. Their owners cannot edit the server, so for security headers and cookies the report says who controls the setting and what you can do, instead of giving you a prompt for code you do not have.

## What it cannot do

**A clean report does not mean your site is secure.** The scanner finds problems and explains the fix; it never changes your code or settings. It does not log in, so it can only point at code that seems to be missing a permission check. It cannot see the spending limits in your OpenAI, Supabase or hosting account, and it does not flood your site to test rate limits. For those topics the checklist says "Confirm yourself" and explains how.

Source code checks match patterns, so some results are false alarms. Those are marked "Needs your review".

## What it sends and where

- **To your site:** ordinary page requests, plus requests for well-known private files. `--active` adds harmless test inputs and tries to read data without logging in. It never submits forms, writes data, guesses passwords, or sends heavy traffic. It skips links that look like they change something, such as `/logout` or `/delete`.
- **To your Supabase or Firebase project:** only with `--active`. It reads at most one row per table and reports column names, never values.
- **To [OSV.dev](https://osv.dev), npm and PyPI:** names of your dependencies, and their versions for OSV.dev, to look up known vulnerabilities and newer releases. Turn this off with `--offline`.

Nothing else leaves your computer. Keys are masked in reports, but a report shows your weak points and a few lines of code around each one, so do not publish it.

## Use it in GitHub Actions

The command exits with code 1 when it finds a high or critical problem. Change the limit with `--fail-on`.

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0  # include git history
- run: python -m pip install git+https://github.com/roggzy/preflightsec
- run: preflightsec --code . -o report.md
```

## Use it with pre-commit

Catch leaked keys and high-severity issues before you commit them. Add this to `.pre-commit-config.yaml` in your project:

```yaml
repos:
  - repo: https://github.com/roggzy/preflightsec
    rev: v0.1.1
    hooks:
      - id: preflightsec
```

Then install the hook once:

```
pre-commit install
```

The hook runs `preflightsec --code . --offline`. You can pass extra flags with `args` (for example `args: ["--fail-on", "critical"]` or `args: ["--ignore", "RULE"]`).

Add `preflight-report.html` to your `.gitignore` before you start. The hook rewrites this report each time it runs, so if the file is saved in git, your commit can be blocked even when no problems are found.

## Handle a false alarm

Put `preflight-ignore` in a comment on the same line or the line above, with the reason:

```js
// preflight-ignore: the HTML comes from our own build step
el.innerHTML = template
```

To turn off a whole rule, use `--ignore RULE`. The report will say it was turned off.

## Try it safely

`tests/demo_site.py` is a deliberately vulnerable site that runs only on your computer:

```
python tests/demo_site.py
preflightsec http://127.0.0.1:8765 --active --open
```

## Contribute

See [CONTRIBUTING.md](CONTRIBUTING.md). False alarms and missed problems are the most useful reports.

MIT license.
