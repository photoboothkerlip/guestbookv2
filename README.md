# Kerlip Digital Guest Book

Requires Node.js 24. No package installation is needed.

From the `guest-book` folder, run:

    node server.mjs

Open http://localhost:8787/crew and sign in with the password printed on first startup. To set a new password, stop the server, run `$env:KERLIP_PASSWORD = 'your-new-password'` in PowerShell, then start the server again. Keep the terminal open while using the app.

## Try the Annual Dinner demo

1. Open **Annual Dinner** in the crew dashboard. Copy the guest tablet and organiser links from Event setup. The demo album PIN is **2468**.
2. Upload a booth photo, then open the guest link. Select the photo, add a name and message, and sign.
3. Open the organiser link and enter the PIN. Download the PDF. Back in the crew dashboard, refresh entries and hide the test entry. The album updates within a few seconds and the next PDF excludes the hidden entry.

## Use at an event

Create a fresh event with its own PIN. On the laptop, open the **Same Wi-Fi** address printed in the terminal, then copy the guest and organiser links from that address so they work on other devices. Keep the host and tablet on the same trusted network. The organiser can download the PDF while connected to that network and keep it for later.

The server stores event data in `data/guestbook.sqlite`. Stop the server before backing up the entire `data` folder. This build serves local HTTP. The laptop must stay on for the album links to work, and the links require access to the laptop's network.

## Custom PDF theme

Open Crew dashboard > Manage > PDF theme. Upload a PNG or JPG under 8 MB.
Recommended artwork is A4 landscape, 3508 x 2480 px. Transparent PNG artwork
can be placed above guest photos using Overlay. Background artwork is drawn
behind photos. Text is always drawn above the artwork.

Use percentages to position the photo, message and guest name areas.
Choose the font, text colour and photo frame colour. Check the sample preview,
then click Save theme. The organiser's next Download PDF uses the saved theme.
Use default theme restores the built-in dusty blue PDF design.

Themes are stored with the event in data/guestbook.sqlite. Existing events
receive the default design until a theme is saved. Keep your existing data
folder when updating. Restart the server after replacing server.mjs.

For the Rock & Roll Night design, choose **Crew > Manage > PDF theme > Entry layout > Rock & Roll Night — backstage scrapbook** and save. The included stage artwork carries the 24 December 2026 event date. Each exported entry uses its own photo, message and name. Message-only entries use a centred note. Pages export at 3508 × 2480 pixels.

## V2 update
Backstage now uses artwork adapted from the supplied reference, with the sample photo and handwriting replaced dynamically. Saved backstage events automatically use the revised artwork. The organiser gallery uses the same theme renderer and supports individual JPEG downloads. Custom themed PDFs export at 3508 x 2480. Back up your data folder, stop Node, replace server.mjs and public files, restart, and refresh the browser. Handwriting uses locally available system fonts; appearance may vary by device. Slideshow and video retain their previous design.


## Custom scrapbook background
In Crew > Manage > PDF theme, select **Scrapbook — custom background**. Upload a background-only PNG or JPG (up to 8 MB; 3508 × 2480 px recommended), preview and save. The original scrapbook's tilted photo, tape, wish card and handwriting geometry stay fixed. The organiser gallery, individual image downloads and PDF use the saved background. Each event has its own theme; existing Rock & Roll themes are unchanged.
