# Branch Check

Find repeated location IDs without discarding legitimate branches that share a website. Useful before a CRM import or a local search audit.

**[Download the free offline checker](https://raw.githubusercontent.com/Synteri/ovs-ai-tools/master/branch-check/index.html)** · [Inspect the source](index.html)

Save the file as `index.html`, open it in a browser and try the four sample rows. If the link displays source, use the download button in the source view. Paste up to 10,000 spreadsheet rows, location ID first and website second, without headers. Copy the report alongside the original rows.

| Location ID | Website | Result |
|---|---|---|
| A | cafe.example/main | Shared website |
| B | cafe.example/west | Shared website |
| B | cafe.example | Duplicate of row 2 |
| C | other.example | Single |

IDs are case-sensitive. The tool flags different hosts under one ID for review. It makes no network requests, changes no records and cannot verify ownership of a website.

### Skip rearranging columns for every import

The free checker takes two columns. The **$19 USD one-time customization** for one layout, plus applicable tax, lets you paste a whole table with headers. The checker finds your two fields even when you move them. Use unique column names and single-line cells.

For example, an export with **Region**, **Web address** and **Store ID** in that order can stay as it is. The customized version ignores Region and matches the other two fields by name. Here’s the report for the four fictional locations above.

| Row | Status | First ID row | IDs on host |
|---|---|---|---|
| 1 | SHARED | 1 | 2 |
| 2 | SHARED | 2 | 2 |
| 3 | DUPLICATE | 2 | 2 |
| 4 | SINGLE | 4 | 1 |

Rows 1 and 2 have distinct IDs, so keep both for review. Row 3 repeats the ID from row 2. If one ID points to different hosts, both rows show CONFLICT.

**[Request a free sample for your layout](mailto:architect@ovsintelligence.com?subject=OVS%20Branch%20Check&body=Please%20check%20this%20layout%20using%20fictional%20rows%20only.%0A%0ALocation%20ID%20header%3A%20%0AWebsite%20header%3A%20%0A%0APlease%20leave%20out%20actual%20records%2C%20files%20and%20credentials.)** or email **architect@ovsintelligence.com** with the subject **OVS Branch Check**. Send only the two column names, identifying which holds the location ID and which holds the website. Leave out records, files and credentials.

OVS Intelligence LLC uses AI to test the layout with fictional data. We’ll email a sample report and confirm availability before you decide. Where available, payment is through Stripe and delivery and support are by email. No subscription or CRM access required.
