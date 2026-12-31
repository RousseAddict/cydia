# RousseAddict Cydia Repo

A flat Cydia/APT repository for legacy iOS (6+), built by GitHub Actions and
served on GitHub Pages: <https://rousseaddict.github.io/cydia/>

## Add an app

Edit `apps.conf` — one line per app, pipe-separated:

```
repo|package|name|section|description
```

- `repo` — GitHub repo name under `RousseAddict` containing `build/*.ipa`
- `package` — reverse-DNS id (e.g. `rousseaddict.oldpipe`)
- `name` — display name in Cydia
- `section` — Cydia category
- `description` — short description

Push to `main`; the workflow rebuilds and redeploys.

### Apps with several per-iOS builds

Tag each ipa with the lowest iOS it runs on (`oldpipe_ios6.ipa`,
`oldpipe_ios8.ipa`; untagged = iOS 6). The app still becomes **one package
with one version**: the `.deb` holds the lowest build as
`/Applications/X.app`, plus the files that differ for each newer build under
`X.app/.variants/iosN/`. Its `postinst` reads the device's iOS version and
installs the newest build the device can run. There is nothing to choose and
nothing to downgrade, and updates reach every iOS version.

Listing the builds as separate versions of one package does not work: APT
picks the candidate by version number only, ignoring `Depends`, so older iOS
versions saw an update that could never install.

## Build

- **CI:** `.github/workflows/build-pages.yml` runs on push, manual dispatch,
  and hourly (to pick up new ipas). Output is deployed to Pages.
- **Local:** `./build.sh public` produces the repo tree in `public/`
  (needs `dpkg-dev`, `bzip2`, `unzip`, `git`).

Version per package is `1.0+<commit-count>`, so a new commit to a source app
repo makes Cydia offer an upgrade.

**Preview without deploying:** run the workflow from any branch other than
`main` (`gh workflow run build-pages.yml --ref <branch>`). It builds the repo
and uploads it as the `cydia-repo-preview` artifact instead of deploying it.
To try it on a device, unzip it, serve it over HTTP
(`python3 -m http.server 8000`) and add `http://<your-ip>:8000/` as the only
source from this repo. Remove the production source while testing: its
`-iosN` versions sort above the preview's.

## Add the repo in Cydia

> Note: GitHub Pages is HTTPS-only with a modern cert, which iOS 6 cannot
> validate. Use an HTTP relay/mirror in front of this Pages URL for on-device
> use; the Pages deployment is the build origin.

Sources → Edit → Add:

```
deb https://rousseaddict.github.io/cydia/ ./
```
