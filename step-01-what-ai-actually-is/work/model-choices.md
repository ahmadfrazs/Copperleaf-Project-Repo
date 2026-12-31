# Model choices

Date: 31 December 2026

## What my app shows today

- Models: Opus 5.6, Sonnet 5.5, Fable 5.2, Haiku 5.5
- Effort settings: Low, Medium, High, Extra

## My pick for each job

| Job | Model | Effort | Why |
|---|---|---|---|
| Matching payments | Haiku 5.5 | low / medium | simple task of matching invoice reference with payment receipt |
| The month-end report | Sonnet 5.5 | low / medium | task of preparing and summarize report from the data |
| Drafting a reminder | Haiku 5.5 | high | task involved of drafting a message subject to review |
| Summarising a customer email | Opus 5.6 | Low | Reading of Email Text and Summarizing the contents involved (reasoning and logic involved for reporting) |
| A decision note for Amira | Opus 5.6 | High | logic and reason work involved as suggestion is required |

## Tested

My Harbourline runs, from field-notes.md rows 20 to 23. All four used the same question, the policy file and the email file.

| Row | Setting | Time | Right? | Sections right? | What it left out or added |
|---|---|---|---|---|---|
| 20 | Haiku 5.5, low, new chat | 20 seconds | date could be traced from the invoice file | found the quotes in order | Quoted 3.5, 4.1, 4.2 and 4.4. Used the rule on who proposes and approves a hold without quoting 4.3. Said it could not confirm the hold. No days-overdue check. |
| 21 | Opus 5.6, medium, new chat | Within Seconds | Based on invoice date 22 Aug and email date 29 Oct, invoice is 68 days old and crossing the 60 days allowed limit. | section 4.3 check and found in order | Quoted 3.5, 4.1, 4.2, 4.3 and 4.4. Left out that the Owner is told if the limit is above 10,000. Said the account must be checked first. No days-overdue check. |
| 22 | Opus 5.6, low, same chat | Within Seconds | Right invoice delay by 68 days crossing the 60 days on 29 Oct 2026. | section 4.3 check and found in order | Quoted 4.1 to 4.4. Left out 3.5 and the over-the-limit rule in 4.1. Added a days-overdue check, counted to 30 December, and said the account must be on hold. |
| 23 | Opus 5.6, low, new chat | Within Seconds | Right invoice delay by 68 days crossing the 60 days. | section 4.3 check and found in order | Quoted 4.1 to 4.4. Left out 3.5. Added a days-overdue check, counted to 30 December, and the names Rosa and Amira. |

### Which jobs the cheaper setting is good enough for

1. Matching payments
2. The month-end report
3. Summarising a customer email

For the month-end report and the customer email: Haiku would do, but I'd still choose the other.

### What always picking the strongest would cost Copperleaf

using fable 5.2 or opus 5.6 for following jobs,

1. Matching payments
2. The month-end report

would cost more.
