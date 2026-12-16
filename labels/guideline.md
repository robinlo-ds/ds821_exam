# Labelling guideline: headline sentiment for the ticker's stock

This guideline is used for the hand-labelled gold set. The same definitions go into the LLM teacher's prompt (notebook 03), so the hand labels and the LLM labels measure the same thing.

**The question for every row:** *Reading only this headline, on the day it was published, would an investor expect the stock price of the company behind the ticker to go up, go down, or neither?*

## Columns to fill in

| Column | Values | Meaning |
| --- | --- | --- |
| `label` | `positive`, `negative`, `neutral` | The expected effect on **this ticker's** stock |
| `about_company` | `yes`, `no` | `yes` if the headline is about the ticker's company or clearly affects it; `no` if it is about something else |
| `note` | free text, optional | Anything unclear, e.g. "don't know the company" |

## Rules

1. **Headline only, no hindsight.** Do not look up what happened to the stock afterwards.
2. **Positive:** news that would usually raise the price. Examples: analyst upgrade or raised price target, earnings or revenue beat, raised guidance, a big contract or approval, a dividend increase or buyback, being acquired at a premium.
3. **Negative:** news that would usually lower the price. Examples: downgrade or lowered price target, earnings miss, cut guidance, lawsuit, investigation or fine, recall, an unexpected CEO departure, a share offering (dilution), bankruptcy risk.
4. **Neutral:** no clear direction. Examples: scheduled events ("to report Q3 earnings on…"), earnings-call transcripts, lists ("95 stocks moving in…"), general market news, opinion without a direction, a rating that is only *maintained*.
5. **Not about the company** (`about_company = no`): label `neutral`, unless the news clearly affects the ticker's company too (for example, a competitor's recall that helps it).
6. **Mixed news** (e.g. "beats on earnings, cuts guidance"): label the part an investor would weigh more. If it is truly balanced, label `neutral`.
7. **Unsure:** give your best guess and write a note. Do not leave `label` empty.
8. Work in the order of the sheet and do not change the `gold_id` column.
