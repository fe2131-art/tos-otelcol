# otelcol for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for otelcol 0.166.0-1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/open-telemetry/opentelemetry-collector
Help / documentation: https://opentelemetry.io/docs/collector/
Source repository: https://github.com/fe2131-art/tos-otelcol
Publisher: fe2131-art

## Package contents

The submitted package (`otelcol-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `otelcol-fe2131art.lang`, `otelcol-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-otelcol#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-otelcol (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: there is no authentication at all, so anyone who can reach the port can inject arbitrary traces, metrics and logs into the container log and telemetry.jsonl in the app data folder; trusted LAN only. This package makes no third-party API calls and sends no data off the NAS: the only exporters are debug (container log) and file (app data folder), and external exporters would connect only if an administrator configured them, which the fixed sample config does not. No analytics or telemetry. Healthcheck exemption: the image ships no shell or probe tool and the binary has no probe mode; service start is verified by the live boot check instead.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: there is no authentication at all, so anyone who can reach the port can inject arbitrary traces, metrics and logs into the container log and telemetry.jsonl in the app data folder; trusted LAN only. This package makes no third-party API calls and sends no data off the NAS: the only exporters are debug (container log) and file (app data folder), and external exporters would connect only if an administrator configured them, which the fixed sample config does not. No analytics or telemetry.
