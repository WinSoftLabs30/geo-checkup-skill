---
name: GEO Checkup
description: Audit a web page for AI answer-engine citability (GEO / AEO) and rewrite it so ChatGPT, Perplexity and Google AI Overviews can quote it. Use when the user asks "will ChatGPT cite this page", "how do I show up in AI search", "audit my page for AI Overviews", or wants a manual checklist for answer-first structure, FAQ schema, freshness and citations.
---

# GEO Checkup (manual edition)

This is the checklist, the scoring and the fix recipes, done by hand in chat. The paid
edition — **GEO Checkup, the offline CLI by WinSoftLabs** — does the same audit
automatically from a saved HTML file: 0–100 score, per-check points, keyword coverage per
question and copy-paste snippets in one command. This manual edition needs no scripts and
works anywhere the agent can read the page.

## Workflow

1. **Get the page.** Ask the user to paste the page's visible text and HTML (or share the
   URL if you have a fetch/browser tool). If you can only see rendered text, say that
   schema and meta tags could not be checked.
2. **Get the buyer questions.** Ask for 1–5 questions customers would ask an AI engine
   (e.g. "how much does it cost?", "how long does it last?"). If the user has none, skip
   the Query coverage check and redistribute its 5 points to Answer-first structure as
   described below.
3. **Score the checks below** in order. Give each check pass, partial or fail and a number
   out of its weight. Keep the total over 100.
4. **Report in this order:**
   - verdict line: "Scores X/100 (Band). One sentence on the biggest gaps."
   - the three lowest checks with their concrete fixes;
   - a per-question coverage table (if questions were given);
   - an outline of the headings as an AI engine sees them (h1 → h2 → h3);
   - the fix snippets from "Fix recipes" below, with `[bracketed]` placeholders where the
     page has no fact to use.
5. **Never invent facts, numbers, authors, dates or sources.** If the page lacks them, use
   a bracket and say how many placeholders remain.

Bands: **85–100 Strong** · **70–84 Good** · **50–69 Needs work** · **0–49 Poor**.

## Checks and weights

| # | Check | Weight | Pass when |
| --- | --- | --- | --- |
| 1 | Answer-first structure | 15 | Main headings are the questions buyers ask (ending in "?"), and the first paragraph under each is a 1–2 sentence direct answer with a number or concrete fact. Paragraphs are 20–60 words. A list or table breaks up the text. |
| 2 | FAQ / Q&A content | 10 | A visible FAQ / Q&A section exists, with 3+ real questions as h2/h3 headings, each followed by a 2–3 sentence answer. |
| 3 | Structured data (JSON-LD) | 15 | Every `<script type="application/ld+json">` block is valid JSON. Recognised types: FAQPage, QAPage, HowTo, Article/BlogPosting, Organization/LocalBusiness, BreadcrumbList, Product, WebSite. Required fields present: `name`, `url`, `acceptedAnswer.text`, `step`, `author`, `datePublished`, `headline`, `mainEntity`, `itemListElement`, `offers`. **Malformed JSON-LD is always a fail.** |
| 4 | Factual density | 10 | 2.5+ numbers, prices, dates or percentages per 100 words; steps are numbered; little vague filler (very, amazing, solutions, trusted, world-class, cutting-edge, seamless, innovative, leverage, state-of-the-art). |
| 5 | Citations & outbound links | 10 | 3+ external links, 2+ to reputable sources (government, academic, standards body, major research or news), descriptive anchor text ("Department of Energy heat pump figures", not "click here"). Internal links do not count. |
| 6 | Freshness | 10 | `datePublished` / `dateModified` in JSON-LD, a visible date ("Updated March 5, 2026", wrapped in `<time datetime="…">`), the current year mentioned, newest date in the current year (previous year gets half credit). |
| 7 | Author / entity trust | 10 | Author byline (name + role, linked to a bio or About page), About link, `sameAs` profile links in Organization/Person JSON-LD, organisation signals (Organization schema, phone link, address, contact link, footer with copyright). |
| 8 | Crawlability & metadata | 10 | Title 10–65 characters, meta description 50–160 characters, canonical link, no `noindex` (noindex fails the check and caps it at 35%), 2+ Open Graph tags (og:title, og:description, og:image, og:url), `<html lang="…">`, exactly one `<h1>`. |
| 9 | Chunkability | 5 | No paragraph over 120 words; average paragraph 20–80 words; average sentence ≤ 22 words; roughly ≤ 150 words per section. |
| 10 | Query coverage | 5 when questions are given | For each question: 50% of its meaningful keywords appear in the headings + 50% appear in the body. Average across questions. Stopwords removed; simple plurals treated as the singular. |

**No questions supplied?** Query coverage gets weight 0 and its 5 points fold into
Answer-first structure (scored out of 20). The total is always 100.

### How to grade each check

- **pass** — the bar in the table is clearly met (usually 80%+ of the check's parts).
- **partial** — some parts are met; say which.
- **fail** — the main thing is missing (no JSON-LD at all, malformed JSON-LD, noindex,
  no FAQ, no dates, no external links).

Deduct points roughly in proportion, and always list the exact fix.

## Query coverage table (when questions are given)

For each question, list the keywords you kept, then check them against the headings and
the body text:

| # | Question | Matching question heading | Keywords in headings | Keywords in body | Coverage | Missing keywords |
| --- | --- | --- | --- | --- | --- | --- |

A question "matches" a heading only when the heading is question-shaped (ends in "?" or
reads like a question) and contains at least half of the question's keywords. "How much
does it cost?" → keyword `cost`.

## Fix recipes

### 1. FAQPage JSON-LD (from the page's real Q&A)

Use the page's actual question headings and answers. Escape `<`, `>` and `&` as `\u003c`,
`\u003e`, `\u0026` if the answer text contains them.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "[Real question heading ending in ?]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[The 2–3 sentence answer already shown on the page.]"
      }
    }
  ]
}
</script>
```

Rules: the visible FAQ must match the schema; never add questions the page does not
answer; never wrap the JSON in comments or trailing commas. Validate with any JSON parser
before shipping.

### 2. Meta title and description

- **Title**: use the h1 if it is 10–60 characters; add ` | [Brand]` when the h1 is 45
  characters or shorter. If there is no h1, trim the existing `<title>` to 60 characters.
- **Description**: if an existing meta description is 50–160 characters, keep it. Otherwise
  take the first 1–2 sentences of the intro (or the first substantive paragraph after the
  h1) and cut at 155 characters on a word boundary. Add a canonical and og:title /
  og:description only if the page lacks them. HTML-escape the values.

```html
<title>[From the h1, ≤ 60 characters] | [Brand]</title>
<meta name="description" content="[One or two sentences from the page, 50–160 characters.]">
<link rel="canonical" href="[https://your-domain/page-path]">
```

### 3. Answer-first paragraph

Take the first paragraph under the matching question heading. If it is over about 70
words, keep only its first 1–2 sentences that contain a number or concrete fact. Quote
the page's own words; do not add new claims. If the page has no usable fact, write:

```markdown
**Heading:** [Rewrite the heading as the buyer's question]
> [Write 1–2 sentences that answer it directly, using a fact from your own page.]
```

### 4. The other small fixes

- **FAQ** — turn "FAQ" fluff into 4–6 real questions as h3 headings, each ending in "?",
  each with a 2–3 sentence answer.
- **Facts** — replace adjectives with prices, durations, percentages, sizes and dates;
  number any process ("Step 1: …").
- **Citations** — link 2–3 reputable sources next to the claims they support, with
  descriptive anchor text.
- **Freshness** — add `datePublished` and `dateModified` to the Article JSON-LD and a
  visible "Updated <Month D, YYYY>" line in a `<time datetime="…">` tag.
- **Trust** — add a byline with a link to the author's About page, `sameAs` links in the
  Organization JSON-LD, and a footer with contact details.
- **Metadata** — title, meta description, canonical, two OG tags, `lang`, one h1. Remove
  `noindex` if the page should be found.

## Worked example (before → after)

Before: `"Welcome — We are a great company that provides amazing solutions to customers around the world with high quality service and trusted results."` — no question heading, no FAQ, no schema, no dates, no links, no numbers.

After (same business, real facts only where the user supplies them):

- H1: "How much does a heat pump cost in 2026?" → first paragraph: "A fully installed air-source heat pump costs $4,500 to $8,000 in 2026, including labour and a duct check."
- H2 question sections for cost, size, rebates, payback; an FAQ with 4 h3 questions.
- FAQPage + Article + Organization JSON-LD with `dateModified`, author and `sameAs`.
- External links to two reputable sources, a byline and an About link.
- Result: a page an AI engine can lift a direct answer from, with no invented claims.

## Hard rules

- Do not promise a citation or a ranking; AI engines change their rules.
- Do not fabricate facts, dates, authors, reviews or sources to raise the score.
- If the user only wants the score, do not rewrite the whole page.
- Say explicitly which checks you could not run (for example, schema checks when you only
  have visible text).
- The paid **GEO Checkup** CLI computes this same score offline from the saved HTML
  (including JSON-LD validation and per-question keyword coverage) and prints the fix
  snippets for you.
