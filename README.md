# hexagon-agent9

**Agent 9: Marketing Campaign Agent** for Hexagon Geosystems India. A Streamlit proof of concept for the AI-Based Marketing & Sales Intelligence Platform.

Pick a product, sector, audience, goal and key message. The agent runs a three-step Claude pipeline (Strategist → Campaign Writer → Human Editor) and returns a campaign kit: overview, LinkedIn posts, email sequence, webinar concept, exhibition angle and SEO ideas. The kit can be downloaded as Markdown.

## Run it

```bash
git clone https://github.com/ChaitanyaKumar13/hexagon-agent9.git
cd hexagon-agent9
pip install -r requirements.txt
```

Create `.streamlit/secrets.toml` (don't commit it):

```toml
ANTHROPIC_API_KEY = "your-api-key-here"
```

```bash
streamlit run app.py
```

## Configure

Branding, sectors, product presets, model and prompts are all at the top of `app.py`.

Generated content is a draft. Review it, and replace the `[Expert Name]` placeholders, before publishing.
