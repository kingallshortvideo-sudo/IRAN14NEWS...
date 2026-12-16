IRAN14 — PUBLISH PACKAGE
========================

WHAT IS THIS
------------
A complete, ready-to-publish copy of the IRAN14 news website.
Everything the site needs (all pages, styles, scripts, 13 images,
3 background videos and the notification sound) is embedded inside
index.html as a single self-contained file. No database, no server
code, no build step — any web host serves it as-is.

THE FASTEST WAY TO PUBLISH
--------------------------
Upload ONE file — index.html — to any web host. That is the whole site.

  * cPanel / shared hosting: open the File Manager, go to public_html
    (or your domain's root folder) and upload index.html. Done.
  * Netlify (free): app.netlify.com/drop — drag index.html onto the
    page, get a live link in seconds. Connect your own domain after.
  * GitHub Pages: push index.html to a repo, enable Pages, done.
  * Vercel / Cloudflare Pages: create a project, drop index.html in.

If you want the assets too (for editing or reuse), upload the whole
iran14-website folder — index.html does not depend on it, so the site
works identically with or without the extras.

WHAT IS IN EACH FOLDER
----------------------
index.html                 The complete website (upload this file).
assets/MANIFEST.csv        List of every extracted file with type + size.
assets/images/             All 13 image files used by the site
                           (backgrounds, posters, picker thumbnails, logo,
                           photos) extracted from index.html.
assets/videos/             background-1/2/3.mp4 — the three looping video
                           backgrounds (compressed for the web, no sound).
assets/audio/              notification-sound.mp3 — the click/notification
                           sound embedded in the site.
source-media/              Your original uploaded media under clean names
                           (photos, flags, textures, the full-size 4K videos'
                           web copies and the original notification wav).
                           The very large original 4K video files were not
                           copied here — the site uses the optimized versions
                           in assets/videos/.

NOTES
-----
* index.html is byte-identical to the tested IRAN14.html build.
* All media is embedded IN the HTML, so the site also works offline
  from a USB stick: just double-click index.html.
* To put it on your own domain (e.g. www.Iran14news.com): publish with
  any host above, then point the domain's DNS to that host — every host
  listed has a "custom domain" guide in its dashboard.
* File sizes: index.html is about 4.3 MB because the videos are inside;
  it loads fine on regular connections and then plays instantly offline.
