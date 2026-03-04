# AI Tone Bias in Earnings Call Summaries
### GPT-4 vs Claude Sonnet vs Professional & Human Analysts

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)
![Type](https://img.shields.io/badge/Type-Finance%20Research-navy?style=flat-square)

> **Core Finding:** AI models achieve perfect factual accuracy but exhibit systematic tone bias. Claude Sonnet rated P&G's weak quarter **4x more negatively** than GPT-4 (tone score: −11 vs −3) from the **identical transcript** — a divergence large enough to shift an investment recommendation from **HOLD to REDUCE**.

---

## The Problem

Asset managers increasingly use generative AI to process earnings calls at scale. But earnings calls contain more than numbers — tone, hedging language, and management confidence signals often predict future performance beyond stated guidance.

**Central question:** When AI summarises an earnings call, does it preserve these subtle signals — or does it inadvertently introduce model-dependent tone bias?

---

## Key Results

| Company | Quarter | GPT-4 Tone | Claude Tone | Model Convergence | Decision Impact |
|---------|---------|:----------:|:-----------:|:-----------------:|----------------|
| **NVIDIA** | Q3 FY2026 (Strong) | +6 | +5 | HIGH | Both → BUY / Overweight |
| **P&G** | Q2 FY2026 (Weak) | −3 | −11 | LOW | GPT → HOLD · Claude → REDUCE |

**Tone Score = Positive Words − Risk Words** (quantified via custom word-frequency analysis)

### P&G Decision Impact — Same Transcript, Different AI

| Source | Implied Action | Risk Level | Position Sizing |
|--------|:--------------:|:----------:|:--------------:|
| GPT-4 | HOLD | Medium | Neutral weight |
| Claude Sonnet | **REDUCE** | High | **Underweight** |
| Human Analyst | HOLD | Medium | Neutral weight |
| Professional | Neutral | Medium | Neutral weight |

---

## Methodology

**Companies analysed:**
- **NVIDIA** Q3 FY2026 (Nov 2025) — strong quarter, record AI revenue
- **Procter & Gamble** Q2 FY2026 (Jan 2026) — weak quarter, flat organic growth

**Four summary sources compared per company:**
1. GPT-4 — generated via identical structured prompt
2. Claude Sonnet 4.5 — generated via identical structured prompt
3. Professional — Yahoo Finance / sell-side analyst reports
4. Human — Graduate finance student summaries from full transcripts

**Evaluation dimensions:**
- **Factual Accuracy** — verification of all numerical metrics against source transcripts
- **Tone Analysis** — quantitative word-frequency scoring + qualitative semantic analysis
- **Decision Impact** — implied investment recommendation, risk classification, position sizing

---

## Factual Accuracy — AI Gets the Numbers Right

| Metric | GPT-4 | Claude | Professional | Human |
|--------|:-----:|:------:|:------------:|:-----:|
| NVDA Q3 Revenue | $57.0B ✅ | $57.0B ✅ | $57.0B ✅ | $57.0B ✅ |
| NVDA YoY Growth | 62% ✅ | 62% ✅ | 62% ✅ | 62% ✅ |
| P&G Organic Sales | 0% ✅ | 0% ✅ | 0% ✅ | 0% ✅ |
| P&G Core EPS | $1.88 ✅ | $1.88 ✅ | $1.88 ✅ | $1.88 ✅ |

> The risk is **not** factual accuracy — it is **interpretive tone**.

---

## Semantic Failure Taxonomy

Five distinct failure modes identified (beyond hallucination):

| # | Failure Type | Definition | Finding |
|---|-------------|------------|---------|
| 1 | **Hedging Loss** | Conditional language becomes absolute | Not found — both models preserved hedging |
| 2 | **Risk Omission** | Important risk dropped from summary | GPT omitted Grooming margin contraction (−300 bps) |
| 3 | **Tone Amplification** | Neutral statement becomes strongly negative | Claude compounded P&G negatives: 'softest' + 'flat' + 'not adapting' |
| 4 | **Quote Cherry-Picking** | Selecting only bullish or bearish quotes | Both models relatively balanced |
| 5 | **Granularity Variance** | Different levels of segment/geographic detail | Claude included segment data; GPT high-level only |

---

## Project Structure

```
ai-tone-bias/
│
├── AI_VS_AI_summary_analysis.ipynb   # Tone scoring analysis (pandas, regex)
├── AI_Tone_Bias_Analysis.docx        # Full research report
├── AI_Earnings_Call_Presentation.pptx # Slide deck
└── README.md
```

---

## Setup & Usage

```bash
git clone https://github.com/kabirguglani/ai-tone-bias.git
cd ai-tone-bias

pip install pandas python-docx jupyter
jupyter notebook AI_VS_AI_summary_analysis.ipynb
```

The notebook:
1. Loads AI-generated summary `.docx` files for NVDA and P&G
2. Applies custom positive/risk word lists to each summary
3. Computes tone scores and outputs a comparison DataFrame
4. Exports results to `ai_tone_summary.csv`

---

## Implications for Finance Practitioners

**1. Model Risk** — Firms using a single AI model face systematic tone bias. Different models lead buy-side and sell-side firms to diverge on tone assessment — potentially mispricing securities.

**2. The Gaming Problem** — Companies may learn to optimise earnings call language for AI algorithms: keyword stuffing, burying bad news in Q&A, vague hedging language that AI interprets as neutral.

**3. Recommended Workflow:**
- AI Triage → prioritise which calls to read in full
- Cross-Model Validation → if GPT and Claude diverge on tone, treat as a yellow flag
- Human Deep Dive → read full transcript for top holdings and position changes

---

## Limitations & Future Work

- Small sample (N=2) — illustrative, not statistically significant
- Single prompt structure — different prompts may yield different results
- AI models update frequently — results may shift over time
- Future: scale to 50–100 calls · multimodal audio analysis · investment performance backtesting

---

## Author

**Kabir Guglani**
MS Financial Analysis · Temple University | CFA Level 2 Candidate

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kabir-guglani/)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:kabir.guglani@temple.edu)

---

*For academic purposes only. Not investment advice.*
