# subscription-manager for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for subscription-manager 3.2.13,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/dh1011/subscription-manager
Help / documentation: https://github.com/dh1011/subscription-manager
Source repository: https://github.com/fe2131-art/tos-subscription-manager
Publisher: fe2131-art

## Package contents

The submitted package (`subscription-manager-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `subscription-manager-fe2131art.lang`, `subscription-manager-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-subscription-manager#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-subscription-manager (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: notifications are off by default, with no ntfy topic and no Gotify server configured, and nothing is sent until you enter them in Settings. If configured, the server sends the subscription name, amount and due date at midnight local time to the ntfy domain you enter (the form is prefilled with https://ntfy.sh) or to your Gotify server. When a subscription has an Iconify icon name, your browser loads that icon's artwork from the public Iconify API (api.iconify.design), revealing the icon name; leave the icon empty to avoid it. Next.js telemetry is disabled and there is no other telemetry. The SQLite database, including any notification credentials stored in plain text, stays in the app data folder only.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: notifications are off by default, with no ntfy topic and no Gotify server configured, and nothing is sent until you enter them in Settings. If configured, the server sends the subscription name, amount and due date at midnight local time to the ntfy domain you enter (the form is prefilled with https://ntfy.sh) or to your Gotify server. When a subscription has an Iconify icon name, your browser loads that icon's artwork from the public Iconify API (api.iconify.design), revealing the icon name; leave the icon empty to avoid it. Next.js telemetry is disabled and there is no other telemetry. The SQLite database, including any notification credentials stored in plain text, stays in the app data folder only.
