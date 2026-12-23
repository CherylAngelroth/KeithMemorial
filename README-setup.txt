# Remembering Keith Angelroth — website starter

## Files
- `index.html` — the complete responsive website.
- `assets/keith-portrait.jpg` — portrait crop made from the photo supplied.

## Add your Google links
Open `index.html` in a text editor and search for `TODO`. Replace each `href="#"` with the relevant URL:
1. `photos`: Google Photos shared album for family photos.
2. `memories`: Google Form for memory submissions.
3. `funeral-video`: Google Photos album for videos that may be played/shared at the visitation.
4. `private-video`: separate, restricted destination for private family videos.
5. `songs`: Google Form for song suggestions.

For Google Forms, configure responses to save to a Google Sheet. The memory form should ask whether the contributor permits public sharing or wants the message kept within the family. Review and publish public messages manually; do not expose the raw response spreadsheet.

## Add the song list
Find the `Songs we're remembering` section in `index.html`. Replace the placeholder list item with approved entries, for example:
`<li><strong>Song Title</strong> — Artist</li>`

## Password protection and privacy
Do NOT add a password in the HTML or JavaScript. A password embedded in a static page can be viewed in the page source and is not secure. Configure password protection at the IONOS hosting/server level (directory protection / protected directory, depending on the hosting product). Confirm the protection applies to the whole site and test it in a private/incognito browser.

The Google Photos albums and Google Forms have their own permissions. The website password does not automatically protect those destinations. Check each album's sharing settings separately. For private videos, use a destination restricted to the family rather than a broadly shared album. Avoid collecting sensitive information in public forms.

## Upload to IONOS
1. Download and unzip the package.
2. Upload `index.html` and the `assets` folder together into the website's document root for `angelroth.com`.
3. Keep the folder structure unchanged so the portrait path works.
4. Enable server-side password protection through IONOS.
5. Test on a phone and desktop, including all four links and the password prompt.

## Accessibility notes
The page includes semantic landmarks, a skip link, descriptive image alternative text, keyboard focus styling, responsive layouts, and reduced-motion handling. Before launch, test contrast, keyboard navigation, screen-reader reading order, zoom/reflow, and the Google Forms/Photos experiences themselves. External services must also be accessible and usable without unnecessary account creation where possible.

## Temporary-site note
When the contribution period ends, you can remove or disable the form/upload links while leaving the approved songs and any family-approved memories visible. Keep private submissions private.
