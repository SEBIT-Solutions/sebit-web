---
name: verify
description: Verify a change to sebit.cz end to end - build, design-system lint, agent rules, changelog, placeholders and a browser pass. Use before a commit, a PR or any claim that the work is done.
---

# Verify a change to sebit.cz

## 1. Always (about 15 seconds)

```bash
npm ci            # only when node_modules is missing or the lockfile changed
npm run verify    # build, lint:ds, check:agents, check:changelog, check:placeholders
```

It must exit 0, and the last line must be "No placeholders left."

## 2. Any visible change

```bash
npx astro preview --port 3105    # in the background, serves the built site
```

- Open every changed page plus `/` and `/kontakt/` at a phone and a desktop width.
- Check the browser console, and that page load makes no third-party request (the privacy page promises this).
- Click through what is interactive: sample report, role catalogue, mobile menu, brief form validation.

## Careful

- Do not submit the brief form: it posts to the live Supabase function and sends a real e-mail.
- A new or renamed URL needs a redirect in `astro.config.mjs`; check that the old address still works.
- Stop the preview server you started.
- Finish by stating what you ran, the result, and what you did not verify.
