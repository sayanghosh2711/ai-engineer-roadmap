# AI Engineering, Plainly

A beginner-friendly guide to **229 AI engineering concepts**, written for college students. It covers LLMs, RAG, system design, agents, backend, evals, security and deployment. Each concept is explained in the same structure: a plain explanation, an analogy, how it works, a worked example, a common mistake, key terms and a quick check question.

The whole site is **one self-contained HTML page**. It has no backend, works offline, and can be hosted anywhere.

## What’s in each concept

| Field | Purpose |
|---|---|
| Plain explanation | What it is, in everyday language |
| Analogy | A familiar comparison, often from student life |
| How it works | 3 to 6 ordered steps |
| Example | A concrete case with real numbers or code |
| Why it matters | Where it shows up in real systems |
| Watch out | The most common mistake |
| Key words | Short definitions of the terms used |
| Going deeper | One step further, for curious readers |
| Quick check | A scenario question with an answer |
| Sources | Links and a check date, for time-sensitive topics |

## Sections

| # | Section | Concepts |
|---|---|---|
| 2 | LLMs | 26 |
| 3 | RAG | 21 |
| 4 | System Design | 27 |
| 5 | Agents | 43 |
| 6 | Backend | 28 |
| 7 | Evals | 33 |
| 8 | Security | 24 |
| 9 | Deployment | 27 |

## Project layout

```
ai-roadmap-site/
├── roadmap-state.json       # source of truth: every concept and its status
├── roadmap-state.json.bak   # previous good state, written automatically
├── content/                 # one JSON file per concept, by section
├── tools/
│   ├── manifest.py          # status, validation and resume tool
│   ├── build_site.py        # builds site/index.html from content/
│   └── writer.py            # helper for writing concept files in batches
├── site/
│   ├── template.html        # page template
│   └── index.html           # the built site (this is what you host)
├── tracks/
│   └── interview-crosswalk.json   # maps interview-roadmap stops to concept IDs
├── ARCHITECTURE.md          # data model, rules and site design
├── BUILD_PLAN.md            # phases and progress
└── RESUME.md                # how to pick up work in a new session
```

## Quick start

You need Python 3. The tools use only the standard library, so there’s nothing to install.

```bash
git clone <your-repo-url>
cd ai-roadmap-site

python tools/manifest.py status    # progress by section
python tools/manifest.py verify    # check state and files are consistent
python tools/build_site.py         # rebuild site/index.html
```

Open `site/index.html` in a browser to view the site.

## Editing content

`roadmap-state.json` is written **only** by `tools/manifest.py`. Don’t edit it by hand.

To change a finished concept:

```bash
python tools/manifest.py reopen <id> --reason "what is changing"
# edit content/<section>/<id>-<slug>.json
python tools/manifest.py start <id>
python tools/manifest.py complete <id>   # validates the file and the style rules
python tools/build_site.py
```

`complete` rejects a file if fields are missing, if sentences are too long, or if it breaks the other style rules in ARCHITECTURE.md. Concepts marked as time-sensitive also need `sources` and `verifiedAt`.

`tools/writer.py` assumes the project lives at `/home/claude/ai-roadmap-site`, which is where it runs in Claude sessions. If you use it elsewhere, pass your own path, for example `write(C, root="path/to/ai-roadmap-site")`.

## Deploying to Netlify

The built site is the single file `site/index.html`, so no build step is needed on Netlify.

1. Commit the rebuilt `site/index.html` along with your changes.
2. In Netlify, choose **Add new project → Import an existing project**, then pick this repository.
3. Leave the **build command** empty, and set the **publish directory** to `site`.

Every push to `main` then redeploys the site automatically. `site/template.html` is also published, but it’s only the empty page template, so there’s nothing sensitive in it.

## Progress and privacy

The page saves reading progress in the visitor’s own browser (`localStorage`). Nothing is sent anywhere. Clearing browser data resets it. The only external request is to Google Fonts, for the Atkinson Hyperlegible typeface.

## Roadmap

- **Phase 1:** all 229 concepts written and validated ✅
- **Phase 2:** `related` and `prerequisites` links, a terminology review, and merging with the AI Engineer Line interview roadmap using `tracks/interview-crosswalk.json`
- **Phase 3:** interface polish and final QA

See BUILD_PLAN.md for details.
