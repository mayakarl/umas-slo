# Uma's SLO website (BUS 3394 demo)

- `index.html`: the public website (menu, our story, events, RSVP, event requests, contact)
- `staff/index.html`: the staff dashboard (log in with conrad@umasslo.com / umas123)

Everything runs in the browser, so no server or build step is needed.

## Put it online with GitHub Pages

1. On github.com, click **New repository**. Name it `umas-slo`, set it to **Public**, and create it.
2. On the new repo's page, click **uploading an existing file**. Drag in everything inside this folder (index.html, images, staff, README.md). Then click **Commit changes**.
3. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main** and folder to **/(root)**, then click **Save**.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/umas-slo/`.
   The staff side is at `https://YOUR-USERNAME.github.io/umas-slo/staff/`.

Forms, RSVPs, sign-ups and staff changes are saved only in each visitor's own browser. Nothing is sent anywhere.
