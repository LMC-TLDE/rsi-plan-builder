# RSI Plan Builder

A one-page tool that helps Lake Michigan College faculty write a regular and substantive interaction (RSI) statement for a distance education course. It's the web version of the RSI Plan Worksheet on the TLDE SharePoint site.

Faculty work through five steps:

1. Describe Your Course
2. Pick Two Categories
3. Set Your Commitments
4. Your Statement
5. Post It

The statement builds as they fill in each step, and they can copy or print it at the end. A checklist in Step 5 flags common gaps, such as a short term with too little contact.

## Privacy

Everything runs in the browser. Nothing typed into the tool is saved, sent, or stored anywhere. Refreshing the page clears it.

## Files

- `index.html`: the whole tool, including its styles and script. It's the only file the site needs.
- `README.md`: this file.

The Copy button only works when the page is served over https, as it is on GitHub Pages. It won't work if someone opens the file straight from their computer.

## Updating the Tool

Everything is in `index.html`. Search for these names to find each part:

| To change | Search for |
|---|---|
| Course format choices in Step 1 | `name="format"` |
| The note that appears for each format | `FORMAT_NOTE` |
| Term length choices in Step 1 | `name="term"` |
| The suggested contact for each term length | `CADENCE` |
| The four substantive categories in Step 2 | `CATEGORIES` |
| The wording of the finished statement | `buildStatement` |
| The Step 5 checklist | `updateChecklist` |

When you change the statement wording, update the RSI Plan Worksheet page, the RSI Reference Guide page, the main RSI page, and the Word worksheet to match. All of them use the same sample statement.

## Known Updates Coming

LMC's course formats are still being finalized in ALC, including whether Online will be split into asynchronous and synchronous. When they're settled, update the Step 1 format choices and `FORMAT_NOTE`, and check the format table on the RSI Reference Guide page.

## Sources

- TLDE RSI pages on SharePoint: RSI: What Counts, RSI Plan Worksheet, and RSI Reference Guide
- Federal definition of distance education, including regular and substantive interaction: 34 CFR 600.2

## Maintained By

Teaching, Learning, and Distance Education (TLDE), Lake Michigan College
