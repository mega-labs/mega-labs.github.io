# mega-labs.github.io

Root of the org site. Only serves `app-ads.txt` for the apps whose store listings point at https://mega-labs.github.io/public/ (ad networks read it from the domain root).

The master copy is https://mobile-app-3238a.web.app/app-ads.txt (the file https://pablosoft.com/app-ads.txt redirects to), rebuilt daily by the `mega-labs/hosting` workflow from the per-account CAS files.
GitHub Pages cannot redirect, so `.github/workflows/sync-app-ads.yml` copies it here daily at 13:00 UTC. Do not edit `app-ads.txt` by hand.
