# fortigate-exporter for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for fortigate-exporter v1.25.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/prometheus-community/fortigate_exporter
Help / documentation: https://github.com/prometheus-community/fortigate_exporter
Source repository: https://github.com/fe2131-art/tos-fortigate-exporter
Publisher: fe2131-art

## Package contents

The submitted package (`fortigate-exporter-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `fortigate-exporter-fe2131art.lang`, `fortigate-exporter-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-fortigate-exporter#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-fortigate-exporter (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: on every Prometheus scrape of /probe, this exporter sends HTTPS GET requests to the FortiGate address you configured in fortigate-key.yaml (its /api/v2 monitor and cmdb endpoints), carrying your FortiGate API token in the Authorization header, and returns the resulting metrics to the scraper; it contacts no other service, sends no analytics or telemetry, and makes no version checks. The token is stored only in fortigate-key.yaml in the app data folder (created mode 600) and is never included in this package. The exporter itself has no login: anyone who can reach http://<NAS>:19003/ can read the metrics and trigger queries to your configured FortiGate over plain HTTP, so keep the port on a trusted LAN only and never expose it to the internet.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: on every Prometheus scrape of /probe, this exporter sends HTTPS GET requests to the FortiGate address you configured in fortigate-key.yaml (its /api/v2 monitor and cmdb endpoints), carrying your FortiGate API token in the Authorization header, and returns the resulting metrics to the scraper; it contacts no other service, sends no analytics or telemetry, and makes no version checks. The token is stored only in fortigate-key.yaml in the app data folder (created mode 600) and is never included in this package. The exporter itself has no login: anyone who can reach http://<NAS>:19003/ can read the metrics and trigger queries to your configured FortiGate over plain HTTP, so keep the port on a trusted LAN only and never expose it to the internet.
