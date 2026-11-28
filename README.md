# hexagon-agent9

**Agent 9: Marketing Campaign Agent** for Hexagon Geosystems India.

A Streamlit proof of concept for the *AI-Based Marketing & Sales Intelligence Platform* (SOW, Section 5). A marketing manager picks a product, event or topic, a sector, an audience, a goal and a key message. The agent returns a complete B2B campaign kit written in Hexagon's brand voice, ready for a human to review and publish.

## Table of contents

- [Why this exists](#why-this-exists)
- [How it works](#how-it-works)
- [What you get](#what-you-get)
- [Inputs](#inputs)
- [Using the app](#using-the-app)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Deployment](#deployment)
- [Configuration](#configuration)
- [Customising prompts and brand voice](#customising-prompts-and-brand-voice)
- [Design decisions](#design-decisions)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [Notes](#notes)

## Why this exists

Building a campaign for a technical product such as a GNSS rover or a slope-monitoring radar normally means a strategy discussion, several rounds of copywriting and a lot of rewording so the result sounds like the local team and not like a template. Agent 9 compresses that first draft into about a minute. It does not replace the marketing team. It gives them a structured starting point that already follows the brand voice, the audience and the goal they chose.

## How it works

Each run goes through a three-step pipeline, with one Claude call per step:

1. **Strategist** writes a short campaign strategy brief (under 350 words) covering positioning, the top three buyer pain points, proof points, tone guidance and the single most important thing every asset must communicate.
2. **Campaign Writer** turns that brief and the manager's inputs into the full campaign kit.
3. **Human Editor** rewrites the draft so it reads like an experienced Indian B2B marketer wrote it. It strips AI-sounding phrases, cuts generic lines and keeps the section structure intact. If this step fails, the app falls back to the unedited draft so the kit is never lost.

```
Manager inputs ──► Strategist ──► Campaign Writer ──► Human Editor ──► Tabbed kit + .md download
                      │                                    │
                      └──► Strategy Brief tab              └── falls back to the draft on failure
```

The app shows live progress ("Step 1 of 3", "Step 2 of 3", "Step 3 of 3") and reports the total generation time when it finishes.

## What you get

The campaign kit has six sections, each shown in its own tab, plus the internal strategy brief:

| Section | Contents |
|---|---|
| Campaign Overview | Angle, audience and what success looks like |
| LinkedIn Campaign | Three posts (proof-led, problem-led, event/demo push) in Hexagon India's house style, each with a suggested visual and an expandable creative preview card |
| Email Campaign | Three-email nurture sequence with subject lines and calls to action |
| Webinar Concept | Title, agenda, target speaker profile and promo blurb |
| Product Launch & Exhibition Angle | Booth hook, live demo idea and lead-capture mechanism |
| SEO Opportunities | Five search queries the audience actually types, each with a content recommendation |
| Strategy Brief | The Step 1 strategy document |

The full kit can be downloaded as a Markdown file (`hexagon_agent9_campaign_kit.md`), so it can be pasted into a document, a CMS or an email tool.

### Creative previews

Each LinkedIn post has an expandable **Creative preview** card. The card shows the post's hook line over a branded background with the product name, so the manager can judge the visual idea before briefing a designer. These cards are rendered in HTML by the app. No image is generated.

## Inputs

- **Scenario type:** Product, Event or Other
- **Details:** a preset Hexagon / Leica / IDS GeoRadar product line, or a custom entry
- **Sector:** Mining, Surveying & Geospatial, Railways, Defence, Infrastructure, or custom
- **Target audience, campaign goal, key message:** prefilled for the three demo products, editable for all

### Preset product lines

The **Details** dropdown includes the three demo products with prefilled audience, goal and message:

- Leica GS18 GNSS RTK Rover
- IDS GeoRadar ArcSAR slope monitoring radar
- Leica RTC360 3D laser scanner

It also lists the wider product families from the manager's list, with free-text fields to fill in:

- Hexagon / Leica Total Stations (TS Series)
- Hexagon GNSS (GS Series)
- Leica Reality Capture (RTC360, BLK360, ScanStation)
- Leica Pegasus
- Leica Machine Control
- IDS GeoRadar (GPR)
- IDS GeoRadar (IBIS, ArcSAR, HYDRA)
- Hexagon MinePlan, MineOperate and MineProtect
- Hexagon EAM (Enterprise Asset Management)
- Hexagon SDx / Smart Digital Reality

Choose **Other (type below)** to enter any product, event or topic that is not in the list. This is also the right choice when the scenario type is Event or Other.

## Using the app

1. Open the app and click **Start the campaign** in the sidebar.
2. Choose a **New scenario** type (Product, Event or Other).
3. Pick an option under **Details**, or choose *Other* and type your own.
4. Pick a **Sector**, or choose *Other* and type your own.
5. Review the **Target audience**, **Campaign goal** and **Key message** boxes. They are prefilled for the demo products. Edit them to fit the actual campaign.
6. Click **Generate campaign** and wait while the three steps run.
7. Read each tab of the kit. Open the creative previews under the LinkedIn tab.
8. Check the **Strategy Brief** tab to see the reasoning behind the content.
9. Click **Download full campaign kit (.md)** at the bottom of the page.

All five inputs must be filled before generation. If one is empty, the app shows a warning and does not call the API.

## Tech stack

- [Streamlit](https://streamlit.io/) for the UI
- [Anthropic Python SDK](https://github.com/anthropics/anthropic-sdk-python) with Claude Sonnet 5 (`claude-sonnet-5`)

Dependencies (`requirements.txt`):

| Package | Minimum version |
|---|---|
| streamlit | 1.35 |
| anthropic | 0.40 |

## Project structure

```
hexagon-agent9/
├── app.py                  # Streamlit app: UI, prompts and the 3-step pipeline
├── requirements.txt        # Python dependencies
├── logo.png                # Branding logo shown in the app
└── .streamlit/
    └── config.toml         # Pins the navy dark theme for every viewer
```

### Inside `app.py`

| Area | What it holds |
|---|---|
| Configuration block | `MODEL`, `BRANDING` and `SECTORS` |
| Styling | Theme colours and the custom CSS that keeps inputs readable |
| Presets | `SCENARIO_TYPES`, `DETAIL_PRESETS` and `DETAIL_OPTIONS` |
| Prompts | `BRAND_VOICE`, `STRATEGIST_SYSTEM`, `WRITER_SYSTEM`, `EDITOR_SYSTEM` and `HUMANIZE_PROMPT` |
| Pipeline | `get_client`, `call_claude` and `run_pipeline` |
| Output helpers | `split_sections`, `linkedin_posts`, `creative_card_html` and `short_label` |
| UI | Sidebar form, status indicator, result tabs and download button |

## Getting started

### Prerequisites

- Python 3.10 or newer (the code uses `X | None` type hints)
- An Anthropic API key

### 1. Install

```bash
git clone https://github.com/ChaitanyaKumar13/hexagon-agent9.git
cd hexagon-agent9
pip install -r requirements.txt
```

A virtual environment is recommended:

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Add your Anthropic API key

Create `.streamlit/secrets.toml` (do not commit this file):

```toml
ANTHROPIC_API_KEY = "your-api-key-here"
```

On Streamlit Community Cloud, add the same key under **App settings → Secrets**.

If the key is missing, the app starts and shows a message asking you to add `ANTHROPIC_API_KEY` to your Streamlit secrets.

### 3. Run

```bash
streamlit run app.py
```

Streamlit prints a local URL, usually `http://localhost:8501`. Open it in a browser.

## Deployment

The app is a single Streamlit script, so it deploys easily to [Streamlit Community Cloud](https://streamlit.io/cloud):

1. Push the repository to GitHub.
2. Create a new app on Streamlit Community Cloud and point it at `app.py` on the main branch.
3. Under **App settings → Secrets**, add `ANTHROPIC_API_KEY`.
4. Deploy. The `.streamlit/config.toml` file is picked up automatically, so every viewer sees the same theme.

Any other host that can run `streamlit run app.py` works as well. Provide the key through the `.streamlit/secrets.toml` file or the host's secrets mechanism.

## Configuration

Everything configurable lives at the top of `app.py`:

- `MODEL`: the Claude model used for all three steps
- `BRANDING`: company name, theme (`navy` or `light`), accent colours and logo path
- `SECTORS`: add a new target industry by adding a line
- `DETAIL_OPTIONS` / `DETAIL_PRESETS`: add or edit product lines and their prefilled audience, goal and message
- `BRAND_VOICE` and the `*_SYSTEM` prompts: tune tone and house style

### Adding a product line

1. Add the product name to `DETAIL_OPTIONS`, above the `"Other (type below)"` entry.
2. Optionally add an entry with the same name to `DETAIL_PRESETS` so the form is prefilled:

```python
DETAIL_PRESETS = {
    "Your product name": {
        "sector": "Mining",
        "audience": "Who the campaign is for",
        "goal": "What the campaign should achieve",
        "message": "The one idea every asset must carry",
    },
}
```

The `sector` value must match an entry in `SECTORS`, otherwise the first sector is selected.

### Adding a sector

Add a line to the `SECTORS` list. It appears in the sidebar dropdown straight away.

### Changing the theme

- `BRANDING["theme"]` switches the app's custom styling between `navy` and `light`.
- `.streamlit/config.toml` sets Streamlit's own theme (background, text and primary colours) for every viewer. Keep it consistent with the `BRANDING` colours.

## Customising prompts and brand voice

- `BRAND_VOICE` holds the voice reference taken from Hexagon's June 2026 corporate presentation. It is shared by the strategist and writer prompts.
- `STRATEGIST_SYSTEM` controls how the strategy brief is framed.
- `WRITER_SYSTEM` and `build_writer_prompt` control the section structure of the kit. The tab layout, the LinkedIn creative previews and the download file all depend on the `##` section headings, so change the headings in the prompt and the parsing code together.
- `EDITOR_SYSTEM` and `HUMANIZE_PROMPT` control the human-editing pass, including which phrases to remove.

## Design decisions

- **Three small calls instead of one large one.** A separate strategy step keeps the content focused on a single positioning angle. A separate editing step is easier to tune than asking the writer to be creative and natural in the same pass.
- **Graceful fallback.** The editor step is the only one that can fail without losing work. If it returns nothing, the unedited draft is used.
- **Generous token budgets with one retry.** Sonnet 5 reasons internally, and that reasoning shares the `max_tokens` budget. Each call has a large budget, and if it still returns no visible text the call is retried once with double the budget.
- **Theme pinned in `config.toml`.** Without it, Streamlit follows each viewer's operating system setting, which produced white-on-white inputs on Windows machines in light mode. The file and the opaque input colours in `app.py` make the app look the same everywhere.
- **Markdown as the export format.** It pastes cleanly into documents, CMS tools and email editors, and it is easy to diff and edit.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| Message about a missing API key | `ANTHROPIC_API_KEY` is not set. Add it to `.streamlit/secrets.toml` locally or to the app's Secrets on Streamlit Community Cloud. |
| "Something went wrong while calling the API" | Check the key, your network connection and your Anthropic account limits. The error text from the API is shown in the message. |
| "The strategy step returned no text" or "The content step returned no text" | The model returned only reasoning. Click **Generate campaign** again. |
| Warning to fill all inputs | One of the five inputs is empty. Pick a Details option or fill every box. |
| Inputs look white-on-white | Make sure `.streamlit/config.toml` is present at the repository root and restart the app. |
| `TypeError` on `str | None` | Python is older than 3.10. Upgrade Python. |
| Logo does not appear | Check that `logo.png` exists at the path in `BRANDING["logo_path"]`. |

## Limitations

- The agent does not browse the web. Product facts come from the model and from the inputs, so specifications and claims need to be checked against Hexagon's own material.
- Output is not saved between sessions. Download the kit before closing the page.
- Each generation makes three API calls, so it uses API credit and takes roughly a minute.
- The creative previews are HTML mock-ups. They are not final artwork.
- The app has no login or user management.

## Notes

- Brand colours are close approximations of the Hexagon corporate deck. Swap in exact hex codes if the brand team provides them.
- LinkedIn posts include `[Expert Name]` placeholders to be replaced with the local experts before publishing.
- Generated content is a draft and should be reviewed by a human before it goes out.
