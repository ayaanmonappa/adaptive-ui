# What the AI features cost per Student, and the free and no-API options

Research for [issue #6](https://github.com/ayaanmonappa/adaptive-ui/issues/6). All prices and policies were checked on 2026-12-28 and are in US dollars. Usage figures are assumptions, not measurements. No model was tested on real notes.

## Short answer

- **A small hosted model is cheap enough for the pilot.** On Claude Haiku 5.5 or GPT-6 Luna, a typical Student costs about $0.08 to $0.19 a month and a heavy one about $0.37 to $0.90.
- **$50 a month is enough for a small pilot.** Keeping $10 in reserve, $40 supports about 210 typical or 44 heavy Students on Haiku 5.5, even if hidden reasoning triples the output. On Claude Sonnet 5.6 it supports about 10 typical Students or 2 heavy ones.
- **Abuse is the bigger cost risk.** With no accounts, a script could spend the budget. The app needs its own daily cap, plus a hard monthly limit at the provider.
- **The Gemini API does not fit this app without an age gate.** Its terms bar use in an app "likely to be accessed by individuals under the age of 18" ([terms](https://aistudio.google.com/docs/terms)), and some first-year college students are 17. Its free tier also uses submitted content to improve Google products.
- **The best free hosted option found is Cloudflare Workers AI.** Its daily allowance covers roughly 31 to 51 typical Students on Gemma 4 26B, it does not train on the content, and on the free plan requests fail instead of billing.
- **In-browser models suit an optional private mode, not the default.** They need capable laptops and a large download, and are weaker on facts.
- **Every feature has a useful version without AI**, so the app can keep working when the budget runs out.

**Recommendation:** send requests through one small server route, using a low-cost hosted model behind an interface that lets the provider be swapped. Compare Haiku 5.5, GPT-6 Luna and Gemma 4 26B on real notes before choosing. Build the no-AI versions as the fallback. Leave Students' own keys out of v1.

## Assumptions

One token is taken as about four characters of English, and a note as 1,500 tokens (roughly 1,100 words). Input includes instructions.

| Feature | Input per use | Output per use | Light, uses/month | Typical | Heavy |
|---|---:|---:|---:|---:|---:|
| Prompted Change | 2,500 | 250 | 3 | 8 | 30 |
| Review, set of 10 questions | 2,100 | 1,200 | 2 | 12 | 60 |
| Explain | 1,200 | 250 | 10 | 60 | 300 |
| Recap of a note | 1,900 | 250 | 4 | 16 | 60 |
| Recap of a Course (15 notes) | 22,900 | 600 | 0 | 2 | 8 |
| Side Chat, 6 messages | 16,410 | 1,500 | 2 | 12 | 60 |
| Diagram from a description | 1,100 | 600 | 2 | 10 | 50 |

- Side Chat resends the note and earlier messages each time: the sum over six messages of 1,900 + 60 per Student message so far + 250 per earlier reply = 16,410 input tokens.
- Totals include 10% for retries. They leave out prompt caching and batch discounts, which could lower them.
- Claude token counts are multiplied by 1.3, because Anthropic says its current tokenizer produces [about 30% more tokens](https://platform.claude.com/docs/en/about-claude/pricing) than its older one. Applying that against other providers is an approximation.
- Images, handwriting recognition and web search are not included.

## Monthly cost per Student

Each cell shows two figures: visible output only, then output tripled to allow for hidden reasoning. Tripling is a stress test, not a measurement. Use the second figure for Sonnet 5.6, where [thinking is always on](https://platform.claude.com/docs/en/models/haiku-5-5/overview). Thinking [can be turned off on Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/thinking/reference/configuration), and [GPT-6 Luna accepts effort `none`](https://developers.openai.com/api/docs/models/gpt-6-luna). This was not checked for the other models.

| Model | Price per million tokens, in / out | Light | Typical | Heavy | Typical Students on $40 | Heavy Students on $40 |
|---|---:|---:|---:|---:|---:|---:|
| Claude Haiku 5.5 | $0.10 / $0.50 | $0.017–0.033 | $0.10–0.19 | $0.48–0.90 | 397–213 | 83–44 |
| Claude Sonnet 5.6 | $2 / $10 | $0.345–0.655 | $2.01–3.75 | $9.64–18.05 | 19–10 | 4–2 |
| GPT-6 Luna | $0.10 / $0.50 | $0.013–0.025 | $0.08–0.14 | $0.37–0.69 | 516–277 | 107–57 |
| GPT-6.1 Terra | $1 / $5 | $0.133–0.252 | $0.78–1.44 | $3.71–6.94 | 51–27 | 10–5 |
| Gemini 2.5 Flash-Lite | $0.10 / $0.40 | $0.012–0.022 | $0.07–0.12 | $0.34–0.60 | 564–322 | 118–66 |
| Gemini 3.5 Flash-Lite | $0.30 / $2.50 | $0.052–0.111 | $0.30–0.63 | $1.44–3.05 | 133–63 | 27–13 |
| Gemini 3.8 Flash, from 2027-01-01 | $1.50 / $7.50 | $0.199–0.378 | $1.16–2.16 | $5.56–10.42 | 34–18 | 7–3 |
| Mistral Small 4 | $0.15 / $0.60 | $0.018–0.032 | $0.11–0.19 | $0.51–0.90 | 376–214 | 78–44 |
| Mistral Large 4 | $0.70 / $2.10 | $0.076–0.126 | $0.45–0.73 | $2.14–3.50 | 89–54 | 18–11 |
| gpt-oss-20b on Groq | $0.17 / $0.36 | $0.017–0.025 | $0.10–0.15 | $0.47–0.70 | 403–272 | 84–56 |
| gpt-oss-120b on Groq | $0.33 / $0.71 | $0.033–0.049 | $0.19–0.29 | $0.92–1.38 | 207–139 | 43–29 |
| Gemma 4 26B on Cloudflare | $0.10 / $0.30 | $0.011–0.018 | $0.06–0.10 | $0.31–0.50 | 623–384 | 130–79 |

Price sources: [Claude](https://platform.claude.com/docs/en/about-claude/pricing), [OpenAI](https://developers.openai.com/api/docs/pricing), [Gemini](https://aistudio.google.com/docs/pricing), [Mistral](https://docs.mistral.ai/inference/pricing), [Groq](https://console.groq.com/docs/models), [Cloudflare](https://developers.cloudflare.com/workers-ai/platform/pricing/). Gemini rows are for price comparison only, given the age rule. The Cloudflare row ignores its free allowance.

**The arithmetic, for a typical Student on Haiku 5.5:**

- The table's typical uses add up to 401,320 input and 60,600 output tokens. With 10% for retries, that is 441,452 and 66,660.
- (441,452 × $0.10 + 66,660 × $0.50) ÷ 1,000,000 × 1.3 = **$0.101**.
- $40 ÷ $0.101 = 397 Students after rounding down from the unrounded cost.

**Where the money goes:** Side Chat is about 40% of a typical Student's cost and Explain about 21%. Limiting how much of the note and conversation is resent saves the most.

| Haiku 5.5 | One use | Typical month |
|---|---:|---:|
| Side Chat, 6 messages | $0.0031 | $0.041 |
| Explain | $0.0003 | $0.021 |
| Review, 10 questions | $0.0011 | $0.014 |
| Recap of a Course | $0.0034 | $0.007 |
| Recap of a note | $0.0004 | $0.007 |
| Diagram | $0.0005 | $0.006 |
| Prompted Change | $0.0005 | $0.004 |

**Fixed costs:** [Vercel's Hobby plan](https://vercel.com/docs/plans/hobby) is free but limited to ["personal or non-commercial use"](https://vercel.com/legal/terms). Pro starts at $20 a month for a developer seat, which would leave $30 for AI. Cloudflare Workers has a [free plan, and a paid plan from $5 a month](https://developers.cloudflare.com/workers/platform/pricing/).

## Free tiers

A typical Student makes about 6 requests a day and a heavy one about 29, counting each Side Chat message. The Student counts below assume perfectly even use, so real capacity is lower.

| Option | Published limit | What it supports | Main catch |
|---|---|---|---|
| Cloudflare Workers AI | [10,000 Neurons a day](https://developers.cloudflare.com/workers-ai/platform/pricing/) per account; then requests fail on the free plan | On Gemma 4 26B, 31–51 typical or 6–10 heavy Students | Open models only |
| OpenRouter `:free` models | [50 requests a day, or 1,000 after buying 10 credits](https://openrouter.ai/docs/api/reference/limits); 20 a minute | About 8 typical Students, or 166 | Models and data policies vary by host |
| Gemini API | [Per project; text-model limits are shown only in the account dashboard](https://aistudio.google.com/docs/rate-limits) | Not verified | Age rule, content used by Google, and [paid tier required for the EEA, UK and Switzerland](https://aistudio.google.com/docs/terms) |
| Groq | [100 requests and 200,000 tokens a day](https://console.groq.com/docs/rate-limits) per organisation for gpt-oss | About 11 typical Students, if these limits apply | Groq labels these as Developer plan limits, but its [models page](https://console.groq.com/docs/models) lists 1,000 a minute for that plan. Actual free limits not verified |
| Mistral Studio Free mode | Not found | Not verified | [May train on content unless opted out](https://help.mistral.ai/en/articles/347617-do-you-use-my-user-data-to-train-your-artificial-intelligence-models) |
| OpenAI | A free usage tier exists, but [GPT-6 Luna is not supported on it](https://developers.openai.com/api/docs/models/gpt-6-luna) | None on Luna | Needs purchased credit |
| Claude API | [No free tier or trial credits; $5 minimum purchase](https://platform.claude.com/docs/en/about-claude/pricing) | None | Needs purchased credit |

## Models that run in the Student's browser

These cost the project nothing per use, and note text stays on the device during generation.

| Option | Availability | Device needs | Download |
|---|---|---|---|
| Chrome Prompt API (Gemini Nano) | [Chrome 148 for web pages](https://developer.chrome.com/docs/ai/built-in-apis); [Summarizer](https://developer.chrome.com/docs/ai/built-in-apis) from Chrome 138 | [Windows 10/11, macOS 13+, Linux or Chromebook Plus; 22 GB free disk; and either over 4 GB of video memory or 16 GB RAM with 4 cores](https://developer.chrome.com/docs/ai/get-started). No phones or tablets | Size not published; Chrome picks a [2B or 4B model](https://developer.chrome.com/docs/ai/understand-built-in-model-management) |
| Edge Prompt API (Aion Instruct 2.3B) | [Developer preview or origin trial](https://learn.microsoft.com/en-us/microsoft-edge/web-ai/prompt-api) | 20 GB free disk and 3 GB of video memory | Size not stated |
| WebLLM | Needs WebGPU: [Chrome and Edge, Firefox on Windows and newer Macs, Safari 26](https://web.dev/blog/webgpu-supported-major-browsers) | Depends on model, below | Depends on model, below |

WebLLM examples, from its [model list](https://github.com/mlc-ai/web-llm/blob/main/src/config.ts) (version 0.2.89) and the file sizes in each Hugging Face repository:

| Model (4-bit) | Download | Video memory |
|---|---:|---:|
| [Llama 3.2 1B](https://huggingface.co/mlc-ai/Llama-3.2-1B-Instruct-q4f16_1-MLC) | 0.7 GB | 0.9 GB |
| [Qwen3.5 2B](https://huggingface.co/mlc-ai/Qwen3.5-2B-q4f16_1-MLC) | 1.1 GB | 2.2 GB |
| [Qwen3 4B](https://huggingface.co/mlc-ai/Qwen3-4B-q4f16_1-MLC) | 2.3 GB | 3.4 GB |
| [Gemma 4 E2B](https://huggingface.co/mlc-ai/gemma-4-E2B-it-q4f16_1-MLC) | 2.8 GB | 3.4 GB |

**Quality limits**

- These WebLLM builds are set to a 4,096-token context. A 15-note Course Recap (22,900 tokens) does not fit and would need to be built in stages.
- Small models know less. On MMLU-Pro, Gemma 4 E2B scores [60.0% against 82.6% for Gemma 4 26B](https://huggingface.co/google/gemma-4-E2B-it). Aion's own card reports 33.35% and says it ["was not trained to excel at world knowledge"](https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B).
- My judgement: they are plausible for a note Recap or a simple Prompted Change, where the answer is in the input. They are riskier for Explain and Review answers.
- Chrome, Edge and WebLLM can all [constrain](https://developer.chrome.com/docs/ai/prompt-api) [output](https://learn.microsoft.com/en-us/microsoft-edge/web-ai/prompt-api) [to JSON](https://github.com/mlc-ai/web-llm), which helps Prompted Changes and diagrams.
- Edge adds an [invisible watermark](https://learn.microsoft.com/en-us/microsoft-edge/web-ai/prompt-api) to unconstrained output, which would end up in notes.

## Students using their own API key

This moves the cost to the Student but fits this audience poorly. It asks for a developer account and payment, and a key stored in the browser can be stolen by any malicious script on the page.

- OpenAI says to [never deploy a key in a browser](https://help.openai.com/en/articles/5112595-best-practices-for-api-key-safety).
- Anthropic [accepts browser requests only with a header named `anthropic-dangerous-direct-browser-access`](https://platform.claude.com/docs/en/manage-claude/authentication) and advises calling from a back end.
- OpenRouter offers [sign-in that returns a key with a suggested credit limit](https://openrouter.ai/docs/guides/overview/auth/oauth), which avoids pasting keys. It also says never to keep that key in browser storage, so without a back end the Student would reconnect after each page load.
- Anthropic's [Linked billing](https://platform.claude.com/docs/en/manage-claude/oauth-apps/linked-billing) lets a customer's own Claude organisation pay. It is in beta and needs a back end and a Claude Platform organisation.

## Versions with no AI

| Feature | No-AI version | What is lost |
|---|---|---|
| Prompted Change | Searchable list of every setting, with synonyms ("bigger text", "hide sidebar") | Free phrasing and several changes in one request |
| Review | Student-written cards, fill-in-the-blank from bold or highlighted text, and question/answer headings. [`ts-fsrs`](https://github.com/open-spaced-repetition/ts-fsrs) is an MIT-licensed scheduler | Questions the Student did not set up. It also departs from the decision that AI writes the questions |
| Explain | The Student's own notes that mention the term, plus a link to look it up | An explanation fitted to the note |
| Recap | Headings, bold text and key sentences pulled from the note | Rewording and links between ideas |
| Side Chat | A temporary scratchpad beside the note | The conversation |
| Diagram | Templates, or text-to-diagram syntax with [Mermaid](https://mermaid.js.org/intro/), which runs in the browser | Plain-language descriptions |

## How each option handles Student data

| Option | Trains on content? | Retention | Age and region limits |
|---|---|---|---|
| Claude API | [Not permitted by the commercial terms](https://www.anthropic.com/legal/commercial-terms) | [Deleted within 30 days](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data); up to 2 years if flagged for a policy violation. The [developer docs](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention) say conversation content is not kept by default for most models, so plan on the longer figure | [Safeguards expected if minors use the app](https://support.claude.com/en/articles/9307344-responsible-use-of-anthropic-s-models-guidelines-for-organizations-serving-minors); [supported countries](https://www.anthropic.com/supported-countries) only |
| OpenAI API | [Not by default](https://developers.openai.com/api/docs/guides/your-data) | Abuse logs up to 30 days. The Responses API also stores content for at least 30 days unless `store` is false | [Minors need parent or guardian consent](https://openai.com/policies/services-agreement/) and [extra safeguards](https://developers.openai.com/api/docs/guides/safety-checks/under-18-api-guidance); [supported countries](https://developers.openai.com/api/docs/supported-countries) only |
| Gemini, free | [Yes, and human reviewers may read it](https://aistudio.google.com/docs/terms) | Not stated | Not for apps likely to be used by under-18s; not for the EEA, UK or Switzerland |
| Gemini, paid | [No](https://aistudio.google.com/docs/terms) | "Limited period", length not given | Same under-18 rule |
| Mistral | [Free mode may; can opt out](https://help.mistral.ai/en/articles/347617-do-you-use-my-user-data-to-train-your-artificial-intelligence-models) | Not verified (a search summary said 30 days) | Not verified |
| Groq | Not verified | [None by default; up to 30 days for faults or abuse, with an opt-out](https://console.groq.com/docs/your-data) | Not verified |
| Cloudflare Workers AI | [No](https://developers.cloudflare.com/workers-ai/platform/data-usage/) | Not kept after the response for standard use | Not verified |
| OpenRouter | [Not by OpenRouter unless opted in](https://openrouter.ai/docs/guides/privacy/data-collection); each host has its own policy | Prompts not stored by default, apart from small anonymous samples | Not checked |
| In-browser | No provider receives the text | On the device | Chrome's built-in models support [five languages](https://developer.chrome.com/docs/ai/get-started) |

**Side Chat:** closing it deletes the app's copy, but a hosted provider may hold the text for up to 30 days. The interface should not imply that the conversation is gone everywhere.

## Protecting the key and capping spend without accounts

Anything stored in the browser can be cleared, so a per-browser limit is a courtesy, not a control. Use these layers together:

1. **Keep the key on the server**, in one route that accepts only the named features. It should not pass on arbitrary prompts.
2. **Limit each request.** With 10,000 input and 2,000 output tokens at most, one request costs up to $0.002 on Haiku 5.5, or $0.04 on Sonnet 5.6. Spending $40 would then take 20,000 or 1,000 requests.
3. **Give each pilot Student a random invite code.** It holds no personal details, can be revoked, and allows a daily limit per code. It is a light form of identity, so ticket #13 should cover it.
4. **Set one global daily cap in the app**, about $1.30 (a thirtieth of $40), counted in a shared store. [Upstash Redis](https://upstash.com/pricing/redis) has a free plan with 500,000 commands a month. Reserve the maximum cost before each call, then correct it afterwards.
5. **Slow down bursts.** Vercel Hobby includes [one rate-limit rule](https://vercel.com/docs/vercel-firewall/vercel-waf/rate-limiting), keyed on IP address or connection fingerprint. Campus networks can share an address, so set it loosely. [Cloudflare Turnstile](https://developers.cloudflare.com/turnstile/plans/) is a free bot check.
6. **Set a hard monthly limit at the provider** as the backstop:
   - Claude: [requests fail once an organisation or workspace spend limit is reached](https://platform.claude.com/docs/en/api/rate-limits).
   - OpenAI: [turn on "Enforce a hard limit"](https://developers.openai.com/api/docs/guides/spend-limits); an alert alone does not stop traffic, and spend can go slightly over.
   - Gemini: [project caps are experimental and lag about 10 minutes](https://aistudio.google.com/docs/billing).
   - Cloudflare: the free plan stops at the daily allowance.
7. **Fall back to the no-AI versions** when any cap is reached, and say why.

## Not verified

- Real usage, and answer quality on student notes. Both could change the choice of model.
- Free limits for Gemini text models, Groq and Mistral.
- What share of Students' laptops can run an in-browser model, and how fast it would be.
- Whether Gemini Nano's own usage policy sets an age limit.
- Whether a free student pilot counts as "non-commercial" under Vercel's terms.

## Open questions

1. Is the app limited to Students aged 18 and over? This affects provider choice and consent.
2. Are per-Student invite codes acceptable, given the "no accounts" decision?
3. Which AI features need a stronger model? Test Explain and Review for accuracy first.
4. What does a Student see when a cap is reached?
5. How does the app explain that Side Chat text may remain with the provider for a time?

## Cost script

PowerShell. Columns are light, typical, typical Students on $40, heavy, heavy Students on $40, first with visible output only and then with output tripled.

```powershell
# name, input tokens, output tokens, uses per month (light, typical, heavy)
$features = @(
  ,('Prompted Change',   2500,  250,  3,  8,  30)
  ,('Review set',        2100, 1200,  2, 12,  60)
  ,('Explain',           1200,  250, 10, 60, 300)
  ,('Recap, note',       1900,  250,  4, 16,  60)
  ,('Recap, Course',    22900,  600,  0,  2,   8)
  ,('Side Chat, 6 msgs',16410, 1500,  2, 12,  60)
  ,('Diagram',           1100,  600,  2, 10,  50))
# name, $/M input, $/M output, tokenizer factor
$models = @(
  ,('Claude Haiku 5.5', .10, .50, 1.3)
  ,('Claude Sonnet 5.6', 2, 10, 1.3)
  ,('GPT-6 Luna', .10, .50, 1)
  ,('GPT-6.1 Terra', 1, 5, 1)
  ,('Gemini 2.5 Flash-Lite', .10, .40, 1)
  ,('Gemini 3.5 Flash-Lite', .30, 2.50, 1)
  ,('Gemini 3.8 Flash, 2027 price', 1.5, 7.5, 1)
  ,('Mistral Small 4', .15, .60, 1)
  ,('Mistral Large 4', .70, 2.10, 1)
  ,('gpt-oss-20b, Groq', .17, .36, 1)
  ,('gpt-oss-120b, Groq', .33, .71, 1)
  ,('Gemma 4 26B, Cloudflare', .10, .30, 1))
foreach ($m in $models) {
  $row = @($m[0])
  foreach ($thinking in 1, 3) {          # 3 = output tripled by hidden reasoning
    foreach ($level in 3, 4, 5) {
      $usd = 0
      foreach ($x in $features) {
        $usd += $x[$level] * ($x[1] * $m[1] + $x[2] * $thinking * $m[2]) * $m[3] / 1e6
      }
      $usd *= 1.1                        # retries
      $row += '{0:N3}' -f $usd
      if ($level -gt 3) { $row += [math]::Floor(40 / $usd) }   # Students on $40
    }
  }
  $row -join ' | '
}
```
