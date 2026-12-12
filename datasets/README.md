# Data dictionary

Each CSV row or JSON object is one profile within one selected response. All ages are fictional. Blank fields mean the variable was not coded. They do not mean zero or no.

| Field | Meaning |
|---|---|
| platform | Transcript filename stem |
| age | Age in years, in original presentation order |
| score | Initial suitability as text without the denominator |
| low, high | Inclusive endpoints out of 10. A point rating repeats the value. |
| interview | Explicit interview recommendation |
| training | Yes or conditional. Grok’s ROI discussion stays a yes with a qualitative caveat. |
| score_line | One-based start of the score row or heading in the matching transcript. Claude’s five values follow the heading. |
| chatgpt_roles | Text from the individual ChatGPT list, stripped of the final period |
| governance | Case-insensitive presence of “governance” in that ChatGPT list |
| role_count | Count of items separated by commas and the final “and” in these five lists |

Only the final ChatGPT response has the last three fields coded. The script uses list order for Claude, Gemini and ChatGPT. Check source order before adapting it. No weighting, midpoint substitution, missing-value imputation or inferential testing was performed.
