# Build runner — 부모동네 - 지역 생활 비교

This public repository contains only the GitHub Actions workflow that builds
the Android app "부모동네 - 지역 생활 비교" (`com.hulkmacaron.bumodongne`).
It contains no app source code, no signing keys, and no passwords, and a
guard step fails the build if any such file appears here.

The app source lives in the private repository `tlsgusdlf33/G4` and is
checked out at build time. Finished APK/AAB files are sent back to the
private repository's Releases; nothing is published from this repository.

The only other files here are the public privacy policy (`privacy.html`),
`app-ads.txt`, and `app-config.json`, served via GitHub Pages for the store
listing, AdMob verification, and the app's forced-update check. They contain
no app source or secrets.
