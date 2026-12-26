# Can AI Financial Research Be Trusted?

**How to verify numbers, quotations and investment claims before you rely on them**

*[Pantheon Open Research](README.md) · OR-04 · 26 December 2026 · Educational demonstration with synthetic data*

Some errors in AI-written research are easy to miss. Suppose a note gives growth as 21.3% where the filing says 12.3%, and follows it with a genuine quotation from the same page. A reader who checks only the quotation may trust the number too.

So can such research be trusted? Only claim by claim, and only as far as each claim has been checked. This note takes a short answer apart, claim by claim, and shows which errors a machine can catch, which it can only flag, and which still need a person.

## One answer, six claims

Here is a source, from a company that does not exist:

> FY2025 revenue increased 12.3%. FY2025 operating margin was 18.5%. FY2025 net income was $64.0 million. We expect input costs to stay elevated.

And here is an answer about it. We wrote it to contain typical errors. No real model produced it.

<picture><source media="(max-width: 600px)" srcset="assets/ai-answer-mobile.png"><img src="assets/ai-answer.png" alt="An invented AI answer checked line by line. Revenue growth of 21.3% is a wrong number. Operating margin of 18.5% matches. Net income in euros has the wrong currency. The quotation about input costs is genuine. There is no evidence that customer churn halved. Lasting pricing power is a judgement." width="100%"></picture>

It reads smoothly from start to finish. Two claims in six agree with the source, and one of those two is the quotation, which is the part a reader is most likely to look up.

The other four fail in different ways. Two contradict the evidence. One has no evidence. One cannot be settled by evidence of this kind at all. A single verdict on the whole answer would hide those differences.

## Check the quotation and the number separately

<picture><source media="(max-width: 600px)" srcset="assets/quote-number-mobile.png"><img src="assets/quote-number.png" alt="A two by two grid. Number right and quotation real: agrees with the source. Number right and quotation invented: right by luck or memory. Number wrong and quotation real: the most persuasive error. Both wrong: nothing to stand on." width="100%"></picture>

A real quotation establishes that some words exist. It says nothing about a figure in the next sentence, and nothing about whether the passage supports the conclusion drawn from it. A correct number with an invented quotation is also a failure, because the evidence offered for it is false even though the number is true.

## Run the check yourself

Pantheon Research Lab is our open-source toolkit for this job. It runs on your own computer, needs no account or key, and calls no AI model. With Python 3.11 or 3.12:

```sh
git clone https://github.com/0xjacobzhao-byte/pantheon-research-lab.git
cd pantheon-research-lab
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
python -m pip install -e .
```

Save this as `check.py` in the same folder and run `python check.py`. The quotation is passed separately, so that it is checked on its own.

```python
from pantheon_lab import audit_claims

source = (
    "FY2025 revenue increased 12.3%. FY2025 operating margin was 18.5%. "
    "FY2025 net income was $64.0 million. We expect input costs to stay elevated."
)
answer = (
    "FY2025 revenue grew 21.3%. FY2025 operating margin was 18.5%. "
    "FY2025 net income was €64.0 million. Customer churn halved. "
    "The growth shows lasting pricing power."
)
result = audit_claims(answer, source, quote="We expect input costs to stay elevated.")

print("quotation:", result["citation"]["status"])
for f in result["findings"]:
    print(f'{f["metric"]}: {f["claim"]} vs {f["source"]} -> {f["status"]}')
for u in result["coverage"]["unresolved"]:
    print("not checked:", u["text"])
print("needs review:", result["review"])
```

```text
quotation: anchored
revenue growth: 21.3% vs 12.3% -> discrepancy
operating margin: 18.5% vs 18.5% -> match
net income: €64.0 million vs $64.0 million -> unit_mismatch
not checked: Customer churn halved
not checked: growth shows lasting pricing power
needs review: True
```

"Anchored" means that the quotation was found word for word. It passes, and two of the figures beside it do not. The last three lines matter as much. The tool did not understand the sentences about churn and pricing power, and it says so. It does not say why, so telling "no evidence" from "a matter of judgement" is left to you. **A checker should always list what it could not read.** Otherwise a pass on part of the page will be taken for the whole.

## What different errors look like

We ran the same source against single-sentence variations. These are actual results from version 1.1.0. Each sentence was tested with "FY2025" in front unless the table shows otherwise.

| The answer says | Result | Why it matters |
|---|---|---|
| Net income was **$64.0 billion** | Discrepancy | Scale errors survive proofreading because the digits are right |
| Net income was **−$64.0 million** | Discrepancy | A profit has become a loss |
| Operating margin was 18.5 **percentage points** | Unit mismatch | Percent and percentage points are different things |
| **FY2024** revenue grew 12.3% | Period mismatch | A true number about the wrong year |
| Revenue grew 12.3% *(no period)* | Needs review | It may be right. The sentence does not say enough to know |
| Revenue **fell** 12.3% | Needs review | Same digits, opposite meaning |
| Revenue grew **12%** | Discrepancy | A false alarm: fair rounding, flagged because the tool compares exactly |
| Management said **"Input costs have peaked"** | Quotation not found | The words are invented. The source says only that costs should stay elevated |
| Revenue grew 12.3% **because of pricing** | Needs review | The number may match. The cause is a separate claim |

The rounding case is there on purpose. The tool is strict and narrow. It reads a small set of English metrics in short passages about one company. It does not read complex tables, resolve who the issuer is, or convert currencies. It will send you to look at things that turn out to be fine.

## What a check can and cannot establish

| Question | Who can answer it |
|---|---|
| Are these words in the document? | Software, exactly |
| Is this figure the same, in sign, unit and period? | Software, within a stated grammar |
| Which sentences were not checked? | Software, if it is built to admit it |
| Is it the right company, segment and accounting basis? | A person, or a much better specified check |
| Does the passage support the conclusion? | A person |
| Is the source itself complete and true? | An auditor, a regulator, or time |
| Is the investment attractive? | You |

A pass means the answer agrees with the source you supplied. The source may still be promotional, out of date or later restated.

## Does asking several models help?

It helps to find disagreement. It does not establish truth. Models are trained on overlapping material and make related mistakes. One study across several hundred language models found that on one leaderboard, when two models were both wrong, they gave the same wrong answer about 60% of the time [[1]](#references). Three models that agree may be one error repeated.

Use disagreement as a map of where to look, and go to the document for the answer.

## A routine for people without Python

1. **List the claims before checking any.** Include numbers written as words ("doubled", "record"), directions, rankings and causes.
2. **Match the period first,** then the company and basis, then the sign, the currency and scale, and only then the digits.
3. **Recompute anything derived.** Growth, margins and multiples can usually be rebuilt from two figures.
4. **Search for each quotation,** then read the sentences on either side of it.
5. **Count what you did not check** and write it down where the reader will see it.

The free [financial-claim-verification Skill](https://github.com/0xjacobzhao-byte/pantheon-research-lab/blob/main/skills/financial-claim-verification/SKILL.md) gives an AI assistant a similar routine, with a label for every claim and a list of what remains unchecked. An assistant following it can still make mistakes, so keep the source open.

## Limits of this note

Every example is invented and chosen to make a point. We have not measured how often any real model makes these errors, and nothing here ranks one provider against another. Our wider approach, in which written rules produce the published figures and AI is used to read, explain and disagree, is described in [Chapter 4 of the methodology](../methodology/04-ai-and-investment-judgement.md).

## References

1. Kim, E., Garg, A., Peng, K. and Garg, N. (2025). Correlated errors in large language models. [arxiv.org/abs/2506.07962](https://arxiv.org/abs/2506.07962)
2. National Institute of Standards and Technology (2024). *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*, NIST AI 600-1. On confident but false output, there called confabulation. [doi.org/10.6028/NIST.AI.600-1](https://doi.org/10.6028/NIST.AI.600-1)
3. Pantheon Research Lab. [Verification details and supported grammar](https://github.com/0xjacobzhao-byte/pantheon-research-lab/blob/main/docs/verification.md). Apache-2.0. The licence covers the Lab, not this article.

---

**Cite as:** Pantheon Research (2026). “Can AI Financial Research Be Trusted?” *Pantheon Open Research*, OR-04, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/how-to-verify-ai-financial-research.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
