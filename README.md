# TheAgentHealth website

Source for **https://theagenthealth.github.io/**. A responsive, accessible static project website built with HTML, CSS, and lightweight JavaScript helpers. No build system, external fonts, analytics, or runtime dependencies.

## Local preview

```sh
python3 -m http.server 8080 --directory site
```

Open http://localhost:8080. Edit files in `site/`.

## Publication

Pushing `main` regenerates the docs from `agenthealth/main`, validates and deploys `site/` to GitHub Pages using this repository's built-in workflow credentials. A daily scheduled run picks up upstream documentation changes; manual workflow dispatch can refresh them immediately. The workflow records the exact documentation source commit in its run summary. Failed generation or validation stops deployment. All source and hosting configuration live in this repository.

## Content

The landing page describes the full platform scope through roadmap Phase 26, per the project owner's editorial direction. The hero dependency view is labeled illustrative. Check the source project's release notes for version-specific implementation coverage.

`site/docs/` is a generated wiki mirroring select guides from `agenthealth/docs/` and
examples from `agenthealth/examples/`. Regenerate it after those change, with a sibling
`agenthealth` checkout available:

```sh
python3 scripts/build_docs.py ../agenthealth
```

This requires `markdown-it-py` (`pip install -r scripts/requirements.txt`). The script is a
local maintenance tool and a required deployment step. Its output (`site/docs/`) is committed for local preview; deployment always regenerates it from current source.
Edit `scripts/build_docs.py`'s `DOCS`/`EXAMPLES` lists to update the main navigation.
Use `ARCHIVED_DOCS` for historical pages that should retain their URLs without
appearing in the sidebar.
The build also refreshes the sitemap. Current guides cover published v0.22.1:
offline AHS conformance, the reference behavioral suite, runnable positive/negative
fixtures, all-phase alignment and publication verification with explicit limits;
Phase 23 local executable adapters and the v1 transport;
Phase 22 redacted observability exports and explicit delivery examples;
Phase 21 CI/CD deployment gates, JUnit/GitHub reports and provider templates;
Phase 20 LangGraph/FastAPI runtime integration; plus vector/database/model
adapters, both SDKs, Kubernetes, release notes and publication verification.
The CI examples embed the shell, GitHub, GitLab, Jenkins and Azure templates.
The landing page credits Sharath K (@sharath568) for his initial Phase 17 contribution.
Historical Phase 16–23 alignment and v0.14.0–v0.22.0 release/verification pages
retain their original scope.
When syncing a new release, update the landing page's release and registry links too.

## Download counter

The homepage loads the same cumulative AgentHealth total as the portfolio: PyPI
via Pepy, npm since October 13, 2026 through yesterday UTC, and Docker Hub pulls
via Shields (Docker Hub does not support browser CORS). Counts load on each page
visit and may be rounded or cached by the providers. If a request fails or times
out after seven seconds, the counter uses the portfolio's fallback values and
shows **Estimated** instead of **Live**. Update those fallbacks in
`site/downloads.js` alongside the portfolio when refreshing the baseline.

## Validation

Pull requests regenerate and validate the site before merge. Publishing remains
handled by the Pages workflow on `main`; documentation-only updates do not
create another software release.

```sh
python3 scripts/validate.py
node --check site/script.js
node --check site/downloads.js
```

Licensed under Apache 2.0.
