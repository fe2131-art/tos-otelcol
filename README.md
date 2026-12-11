# otelcol for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for otelcol 0.166.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/open-telemetry/opentelemetry-collector
Help / documentation: https://opentelemetry.io/docs/collector/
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

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: there is no authentication at all, so anyone who can reach the port can inject arbitrary traces, metrics and logs into the container log and telemetry.jsonl in the app data folder; trusted LAN only. This package makes no third-party API calls and sends no data off the NAS: the only exporters are debug (container log) and file (app data folder), and external exporters would connect only if an administrator configured them, which the fixed sample config does not. No analytics or telemetry. Root-start exemption: the official image declares User 10001:10001 and has no shell or setup step, so nothing can chown the TOS data folder or drop privileges; a root-owned data folder would make telemetry.jsonl unwritable for uid 10001 and the file exporter would fail. Root only affects file ownership inside the mounted data folder

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: there is no authentication at all, so anyone who can reach the port can inject arbitrary traces, metrics and logs into the container log and telemetry.jsonl in the app data folder; trusted LAN only. This package makes no third-party API calls and sends no data off the NAS: the only exporters are debug (container log) and file (app data folder), and external exporters would connect only if an administrator configured them, which the fixed sample config does not. No analytics or telemetry.
