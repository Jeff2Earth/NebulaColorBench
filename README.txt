Nebula Color Bench - standalone web app
Designed by Jeff Patrick

Files (upload all of them to the same folder):
  index.html              the app (fonts and TIFF reader built in)
  manifest.webmanifest    makes it installable
  sw.js                   lets it work offline
  icon-192.png, icon-512.png, icon-maskable-512.png

Hosting on GitHub Pages:
  1. Create a new repo, e.g. NebulaColorBench, and upload all six files.
  2. Settings > Pages > Deploy from branch > main / root > Save.
  3. Open https://jeff2earth.github.io/NebulaColorBench/ in Chrome.
  4. Chrome menu > Add to Home screen > Install.

Updating later: upload the new index.html and change VERSION in sw.js
(for example ncb-v5 to ncb-v6) so installed copies pick up the change.

On a computer you can also just double-click index.html. Offline install
needs the hosted version, because browsers don't install apps from files.
