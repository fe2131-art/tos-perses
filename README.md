# perses for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for perses v0.55.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/perses/perses
Help / documentation: https://perses.dev
Source repository: https://github.com/fe2131-art/tos-perses
Publisher: fe2131-art

## Package contents

The submitted package (`perses-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `perses-fe2131art.lang`, `perses-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-perses#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-perses (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: Perses itself sends no analytics or telemetry; it only connects to the data sources (for example a Prometheus server) and identity providers that you configure, sending your queries and any credentials you store for them to those servers. Native authentication is enabled with no default credential: sign up immediately on first start and restart the app, after which sign-up is disabled automatically; every signed-in user has full permissions, and the unauthenticated /metrics endpoint exposes process metrics, so keep it on your trusted LAN only. Root-start exemption: the start wrapper must run as root to seed config.yaml, generate the random encryption key and chown the TOS data folder to uid 65532, then drops privileges with chpst; Perses itself runs as the unprivileged nonroot user uid/gid 65532

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: Perses itself sends no analytics or telemetry; it only connects to the data sources (for example a Prometheus server) and identity providers that you configure, sending your queries and any credentials you store for them to those servers. Native authentication is enabled with no default credential: sign up immediately on first start and restart the app, after which sign-up is disabled automatically; every signed-in user has full permissions, and the unauthenticated /metrics endpoint exposes process metrics, so keep it on your trusted LAN only.
