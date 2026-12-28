# packages-repo

Precompiled packages for OpenMANET.

The [OpenMANET 1.10 mirror](https://openmanet.net/packages/1.10/index.html)
uses the OpenWrt 24.10 distribution. To use the mirror, replace
`https://openmanet.github.io/packages-repo/` with
`https://openmanet.net/packages/1.10/` and keep the rest of the feed URL,
including `24.10/`, unchanged.

Each push to `1.10-dev` builds that branch with the Pages builder and publishes
it to S3. GitHub Pages continues to serve `main` independently. Package files
upload before indexes. Older files remain available.
