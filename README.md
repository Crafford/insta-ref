# insta-ref

Just a page with a quick view of selected instagram post references. Paste a post link and it shows up as a thumbnail. Links are stored in your own Google Sheet.

It's a single HTML page with no build step and no dependencies.

## Set up

1. Open the page. It shows the steps and the script to paste into your sheet (**Extensions > Apps Script**).
2. Deploy the script as a web app, with "Execute as" set to **Me** and "Who has access" set to **Anyone**.
3. Paste the web app URL into the page. It's remembered in that browser.

Don't commit your web app URL to this repository. Anyone who has it can edit your board.

## The sheet

| Column | What it does |
| --- | --- |
| Link | The Instagram post. You can also paste links straight into the sheet. |
| Artist | Optional. Adds a filter to the board. |
| Notes | Optional. Only shown in the sheet. |
| Shape | Optional. Sets the thumbnail shape, such as `4:5` or `1:1`, if the automatic one is off. |
| Added | Date added. |

## Good to know

- Posts are shown with Instagram's own embeds, so private or removed posts can't be displayed.
- Only the posts near your screen are loaded, so large boards stay light.
