# Local contacts

A small, mobile friendly contact directory. Open `index.html` to preview the included sample contacts. To connect a sheet, follow the setup below.

## Google Sheet format

Use one header row followed by one contact per row. Keep the header names exactly as shown:

| name | phone | country_code | enabled | address | area_name | city | state | pin_code | map_url | landmark | railway_distance | is_main |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ananya Rao | 9876543210 | +91 | yes | 18 Lake View Road | Indiranagar | Bengaluru | Karnataka | 560038 | https://maps.google.com/?q=18+Lake+View+Road+Indiranagar | Opposite Indiranagar Metro Station | 4.2 km | yes |

Set `enabled` to `yes` to show a contact or `no` to hide it. A blank value is treated as enabled. `country_code` is used to build the WhatsApp link. Enter it separately (for example `+91`) and enter only the local number in `phone`; the page avoids adding the code twice if the number already starts with it. `railway_distance` and `is_main` are optional. Set `is_main` to `yes` for the main location to highlight it; use a blank value or `no` for regular locations. `map_url` should be a full Google Maps link. PIN codes are best entered as text to preserve leading zeroes.

## Connect the sheet

1. Create a tab named `Contacts` and use the headers in the table above.
2. In the sheet, choose **Extensions → Apps Script**. Paste in [`Code.gs`](Code.gs), replace `PASTE_GOOGLE_SHEET_ID_HERE` with the ID from the sheet URL, and save.
3. Choose **Deploy → New deployment → Web app**. Set **Execute as** to your account and access to **Anyone**, then deploy and authorize it. Copy the deployment ID from its URL (the part between `/s/` and `/exec`).
4. In [`app.js`](app.js), replace both `PASTE_GOOGLE_SHEET_ID_HERE` and `PASTE_DEPLOYMENT_ID_HERE` with your values. The sheet ID is hardcoded in the page as requested. Publish/host the page again.

The sheet and endpoint are public to anyone with the page and endpoint URLs. Don't put private information in this directory.
