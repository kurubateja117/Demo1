# Folio — résumé builder and job fit checker

Download index.html and open it in a modern browser. No build, account, API key or network access is needed.

1. Choose **Load example** or enter your own details. The preview updates as you type.
2. Open **Check job fit** and paste a job description. Review missing words against your actual experience.
3. Draft a summary, review the suggested lines and optionally apply them. Edit before printing.
4. Select **Print / Save PDF** and choose Save as PDF. Turn off browser headers and footers.

## How it works

Coverage is the percentage of distinct job terms found in the résumé after filtering common English words and numbers. It uses exact tokens, so synonyms and related word forms can be missed. It does not simulate a particular employer’s ATS.

The extractive assistant compares normalized term-frequency vectors using cosine similarity and proposes up to two relevant lines from experience and projects. It uses no generative model. Check for headings or incomplete sentences.

## Privacy and testing

The app does not store or transmit entries. Closing or reloading loses edits. Keep personal information out of public issues and commits.

For a smoke test, load the example and check that Tableau is missing. Add Tableau to the sample skills and verify 100% coverage. Clear the example and confirm the preview resets.
