# Help Desk Toolkit

A personal IT support reference: troubleshooting guides, commands, escalation rules, and ticket templates.

Live site: https://tsyruk.github.io/helpdesk-toolkit/

## Run locally

```
pip install -r requirements.txt
mkdocs serve
```

Then open http://localhost:8000. Edits show up instantly.

## Add a page

1. Create a `.md` file in the right folder under `docs/`.
2. Add it to the `nav:` section in `mkdocs.yml`.
3. Commit and push to `main`. The site redeploys in about a minute.

All content is generic. No real company, user, or internal system details belong in this repo.
