# cncjs for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for cncjs v1.14.2,
packaged unmodified from the official upstream Docker image.
Official site: https://cnc.js.org/
Help / documentation: https://cnc.js.org/docs/
Publisher: fe2131-art

## Package contents

The submitted package (`cncjs-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `cncjs-fe2131art.lang`, `cncjs-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no data to third-party APIs; update checks and anonymous usage-data collection are disabled, and serial connections go only to a machine the administrator connects. Root-start exemption: the image declares no User (root is its own default and its Node.js runtime lives under /root) and the entrypoint must create the generated credentials and configuration in the TOS data folder, which may be root-owned; serial device access for machine control also conventionally needs root.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no data to third-party APIs; update checks and anonymous usage-data collection are disabled, and serial connections go only to a machine the administrator connects.
