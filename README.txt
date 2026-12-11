MOCKINGBIRD - hosting-ready folder
===================================

Everything here is static: no server, build step or database needed.

  index.html              the app (fonts are built in)
  vendor/html2canvas.min.js   PNG export library (self-hosted, v1.4.1)
  favicon.png, apple-touch-icon.png   browser and phone-home-screen icons
  og-image.png            link-preview picture (1200x630)
  LICENSE                 MIT license (replace the copyright name with yours)
  THIRD_PARTY_NOTICES.txt licenses of the included script and fonts
  .gitignore              files Git should skip (system, editor and build leftovers)

Publish it
----------
Netlify:  go to app.netlify.com/drop and drag this whole folder onto the page.
Cloudflare Pages / GitHub Pages: upload or push the folder contents as they are.
Own hosting (for example Arnes web space): upload everything over SFTP, keeping
the folder structure, so index.html sits in the web root.

Before you share the link
-------------------------
Social networks and chat apps want an absolute address for the preview image.
Open index.html and change the two lines

  <meta property="og:image" content="og-image.png">

to your real address, for example

  <meta property="og:image" content="https://your-domain.example/og-image.png">

Notes
-----
- Photos people add to a mockup stay in their own browser. Nothing is uploaded.
- After the first load the page needs no internet connection, so it also works
  when opened straight from a disk.
