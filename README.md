# hexagon-agent9

**Agent 9: Marketing Campaign Agent** for Hexagon Geosystems India.

A Streamlit proof of concept for the *AI-Based Marketing & Sales Intelligence Platform* (SOW, Section 5). A marketing manager picks a product, event or topic, a sector, an audience, a goal and a key message. The agent returns a complete B2B campaign kit written in Hexagon's brand voice.

## How it works

Each run goes through a three-step pipeline, with one Claude call per step:

1. **Strategist** writes a short campaign strategy brief covering positioning, buyer pain points, proof points and tone.
2. **Campaign Writer** turns that brief into the full campaign kit.
3. **Human Editor** rewrites the draft so it reads like an experienced Indian B2B marketer wrote it. It strips AI-sounding phrases, cuts generic lines and keeps the section structure intact. If this step fails, the app falls back to the unedited draft so the kit is never lost.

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

The full kit can be downloaded as a Markdown file (`hexagon_agent9_campaign_kit.md`).

## Inputs

- **Scenario type:** Product, Event or Other
- **Details:** a preset Hexagon / Leica / IDS GeoRadar product line, or a custom entry
- **Sector:** Mining, Surveying & Geospatial, Railways, Defence, Infrastructure, or custom
- **Target audience, campaign goal, key message:** prefilled for the three demo products, editable for all

## Tech stack

- [Streamlit](https://streamlit.io/) for the UI
- [Anthropic Python SDK](https://github.com/anthropics/anthropic-sdk-python) with Claude Sonnet 5 (`claude-sonnet-5`)

## Project structure

```
hexagon-agent9/
├── app.py                  # Streamlit app: UI, prompts and the 3-step pipeline
├── requirements.txt        # Python dependencies
├── logo.png                # Branding logo shown in the app
└── .streamlit/
    └── config.toml         # Pins the navy dark theme for every viewer
```

## Getting started

### 1. Install

```bash
git clone https://github.com/ChaitanyaKumar13/hexagon-agent9.git
cd hexagon-agent9
pip install -r requirements.txt
```

### 2. Add your Anthropic API key

Create `.streamlit/secrets.toml` (do not commit this file):

```toml
ANTHROPIC_API_KEY = "your-api-key-here"
```

On Streamlit Community Cloud, add the same key under **App settings → Secrets**.

### 3. Run

```bash
streamlit run app.py
```

## Configuration

Everything configurable lives at the top of `app.py`:

- `MODEL`: the Claude model used for all three steps
- `BRANDING`: company name, theme (`navy` or `light`), accent colours and logo path
- `SECTORS`: add a new target industry by adding a line
- `DETAIL_OPTIONS` / `DETAIL_PRESETS`: add or edit product lines and their prefilled audience, goal and message
- `BRAND_VOICE` and the `*_SYSTEM` prompts: tune tone and house style

## Notes

- Brand colours are close approximations of the Hexagon corporate deck. Swap in exact hex codes if the brand team provides them.
- LinkedIn posts include `[Expert Name]` placeholders to be replaced with the local experts before publishing.
- Generated content is a draft and should be reviewed by a human before it goes out.
