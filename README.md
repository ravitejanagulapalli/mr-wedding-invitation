# Ramyasri & Mahesh — Wedding Invitation

A single-page wedding invitation website: photo slideshow, countdown to the muhurtham, ceremony timeline, venue directions and family details in Telugu.

Everything lives in `index.html`; photos are in `photos/`, and `link-preview.jpg` is the image shown when the link is shared on WhatsApp and other apps.

## Put the site live with GitHub Pages

1. On GitHub, open this repository and go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose branch **main** and folder **/ (root)**, then click **Save**.
4. Wait a minute or two. The site will be live at
   **https://ravitejanagulapalli.github.io/mr-wedding-invitation/**

The site stays live as long as the repository is public and Pages stays switched on; it costs nothing. Every change pushed to `main` goes live automatically within a couple of minutes.

## Making changes

- **Text, events, times:** edit `index.html`. The ceremonies are in the `evs` list near the bottom of the file.
- **Photos:** add a `.jpg` to `photos/`, then add it to the `P` list near the bottom of `index.html` (file name, horizontal focus point, description). The numbers in `[0,1,2,5,6]` choose which photos appear in the top slideshow; `[3,4,6,1,2,0,5]` choose the photo strip.
- **Link preview not updating on WhatsApp:** WhatsApp caches previews. Sharing the link with `?v=2` added at the end shows the new image.

## Optional: your own domain

Buy a domain (for example `ramyasriweds.in`), add it in **Settings → Pages → Custom domain**, and follow GitHub's DNS instructions. Then update the `og:url` and `og:image` addresses at the top of `index.html` to the new domain.
