# idealine

**Understand the term. Read the evidence.**

idealine turns a research term from any field (AI, biology, psychology, physics, …)
into a timeline: when papers started using it, how its meaning shifted, and the
abstract sentences behind each step, with links to read further. Browse the
sample and copy a passage with its source. The evidence comes
before the optional model interpretation; this is a reading aid, not a complete
history or a claim about who coined the term.

**[Open idealine →](https://idealine.yilinye.com/)**

## Use it in the browser

Open a ready-made brief, or type a term and press **Find sources**. Nothing to install.

- **Free mode (no key):** source passages, suggested starting papers, year filters,
  quote copying, and a small phrase-usage chart.
- **With your own model key:** suggested meaning labels and optional timeline diagnostics.
  Pick Claude (Anthropic), OpenAI, Gemini,
  or OpenRouter, paste your key, and the page calls that provider straight from your browser.
  One request per term, roughly 15–25k input tokens, billed to your account.

**About your key:** the site is static (GitHub Pages) and has no server, so the key goes only
from your browser to the provider you picked. It stays in the tab unless you tick
"Remember my key on this device" (then it sits in this browser's localStorage until you press
"Forget saved keys"). Anyone who can open your browser's devtools could read a remembered key,
so do not tick it on a shared computer. A spending limit on your provider account is a good idea.

The briefs for **world model**, **in-context learning**, and **vibe coding** each
include three selected passages checked against their linked abstracts on
2026-11-17. Reading notes describe those passages; they do not establish historical
priority. Other terms use automatic starting points from the sample.

Open **Browse the evidence** to filter by year or suggested meaning. **Method &
limitations** contains the original model summary, timeline, and diagnostics.
Live and loaded results can be downloaded as a self-contained HTML page or JSON
under **Downloads & tools**.

The interface and selected reading notes are in English and Simplified Chinese
(the 中 / EN buttons). Source passages stay in their original language. Switching
an exported page's interface does not translate its saved model output.

## Use it from the command line

You need [uv](https://docs.astral.sh/uv/getting-started/installation/) (one install command).

**1. Without an API key** (source passages and phrase counts):

```bash
uvx --from git+https://github.com/Yilinista/idealine idealine "mixture of experts" --no-llm
```

**2. With eras and milestones**, using your own [Anthropic API key](https://console.anthropic.com/):

```bash
export ANTHROPIC_API_KEY=...
uvx --from git+https://github.com/Yilinista/idealine idealine "mixture of experts" --alias "mixture-of-experts"
```

It asks before calling the API (one request per term), then writes `mixture-of-experts.html`,
`.md`, and `.json`. The page is self-contained, so you can share it or put it on any static host.

Tips:
- OpenAlex gives everyone on a network a small free daily budget (each term uses 4–16
  requests). If you hit it, get a [free OpenAlex key](https://help.openalex.org/api/authentication/)
  (in the browser: "Settings → More options", which lists the sign-up steps; on the command line: `export OPENALEX_API_KEY=...`).
- Spell terms out. Acronyms like "RSI" also match finance and medicine.
- Add other spellings (`--alias`, or the "Other spellings" box). The singular/plural of the
  last word is added for you (*world model* also finds *world models*).
- Very old dates in OpenAlex are sometimes wrong, so records from before a term was in regular
  use are marked "date may be wrong".
- It works for any field OpenAlex covers, not only AI. Most ready-made examples are AI terms;
  CRISPR is the first from another field.

## How it works

1. **Harvest:** [OpenAlex](https://openalex.org) (free, no key) gives papers per year that use
   the exact phrase in the title or abstract, plus the earliest and most-cited papers of
   each year. idealine keeps the abstract sentences that use the term.
2. **Analyze:** the model (Claude by default on the command line; your choice in the browser) reads only those sentences and proposes eras and milestones. Every item
   must cite sentence IDs; anything without evidence is dropped.
3. **Resolve:** works that the sentences name but that were not sampled (e.g. "Good, 1965") are
   looked up in OpenAlex. Unmatched ones are drawn dashed.
4. **Render:** a reading brief in one self-contained HTML page, plus Markdown and
   the JSON data. Quotation links always point to the work containing the passage,
   even when a milestone names a different work.

## Claim mode

Want to know whether one claim of one paper held up? `idealine claim` reads the
sentences where later papers cite it (from Semantic Scholar) and labels each one
supports, refutes, refines, or mentions:

```bash
idealine claim "Compute-optimal models should scale data and parameters equally" --seed arXiv:2203.15556
```

## Options

| Flag | What it does |
|---|---|
| `--alias TEXT` | Another spelling to include (repeatable) |
| `--no-llm` | Skip the model; no key needed |
| `--model ID` | Claude model (default `claude-opus-5-5`) |
| `--effort` | `low`, `medium` (default), or `high` |
| `--meaning TEXT` | Which meaning you have in mind; other meanings of the same words are set aside |
| `--roots` | Also count what the papers cite, by year (about 10–20 more OpenAlex requests) |
| `--lang` | `en` (default) or `zh`: write the summary, eras and notes in Simplified Chinese |
| `--out DIR` | Output folder (default: current folder) |
| `-y, --yes` | Do not ask before calling the API |
| `--no-cache` | Refetch instead of using cached API responses |

`idealine render page.json` rebuilds the HTML from saved data without any API calls.
`idealine roots page.json` adds the roots section to saved data (OpenAlex only, no model call).

## Limits (please read)

- **Labels can be wrong.** Eras and milestones are model judgments. Read the quotes.
- **Abstracts only.** Books and old essays without abstracts show up only when newer papers
  name them, so the true origin of a term can be missing.
- **Exact phrase.** Papers that describe the idea in other words are not counted.
- **"Earliest found" is not "first ever".** It is the earliest paper OpenAlex has with the phrase.
- **Dates come from OpenAlex.** A few early records are misdated; the page marks the suspicious ones.
- **Selections are a starting point.** Automatically selected passages omit title-only
  matches, missing dates, and flagged dates. These records remain in the evidence browser.
  Meaning labels are model suggestions. The count chart includes unrelated meanings.

## Feedback

Launched on X on 2026-11-17 ([the post](https://x.com/fairyyy999/status/2122762424205885481); where and what was posted: [LAUNCH.md](LAUNCH.md)).
Try a term you care about and
[leave feedback](https://github.com/Yilinista/idealine/issues/new?template=feedback.yml) (a short form): what was useful, what was
wrong, which term you want next. Changes made from feedback are logged in [FEEDBACK.md](FEEDBACK.md).

## Development

```bash
git clone https://github.com/Yilinista/idealine && cd idealine
uv sync
uv run pytest                          # Python tests, offline
node --test tests/*.test.mjs           # browser-code tests and page checks, offline (Node 20+)
node scripts/check_pages.mjs --refresh # re-fetch the real-term snapshots, then check every result page
uv run python scripts/build_gallery.py # rebuild docs/ (site + gallery) from src/idealine/web and docs/terms/*.json
python3 -m http.server -d docs 8000    # preview the site at http://localhost:8000
```

## License

MIT
