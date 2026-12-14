# lms for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for lms 3.84.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/epoupon/lms
Help / documentation: https://github.com/epoupon/lms
Source repository: https://github.com/fe2131-art/tos-lms
Publisher: fe2131-art

## Package contents

The submitted package (`lms-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `lms-fe2131art.lang`, `lms-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-lms#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-lms (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default this package sends nothing out and performs no update checks; there is no telemetry. Only when a user links an account or an administrator adds a feed does LMS contact ListenBrainz (api.listenbrainz.org, scrobbling and listen sync), Last.fm (ws.audioscrobbler.com, scrobbling), MusicBrainz / AcousticBrainz (musicbrainz.org / acousticbrainz.org, metadata lookups) or podcast RSS feeds an administrator adds. First launch shows a setup assistant where you create the administrator account; there is no default password and the demo account is off. Plain HTTP, trusted LAN only, never expose it to the internet. Jukebox mode is unavailable in this container because no audio device is attached. This package is not affiliated with or endorsed by the LMS project.

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default this package sends nothing out and performs no update checks; there is no telemetry. Only when a user links an account or an administrator adds a feed does LMS contact ListenBrainz (api.listenbrainz.org, scrobbling and listen sync), Last.fm (ws.audioscrobbler.com, scrobbling), MusicBrainz / AcousticBrainz (musicbrainz.org / acousticbrainz.org, metadata lookups) or podcast RSS feeds an administrator adds. First launch shows a setup assistant where you create the administrator account; there is no default password and the demo account is off. Plain HTTP, trusted LAN only, never expose it to the internet. Jukebox mode is unavailable in this container because no audio device is attached. This package is not affiliated with or endorsed by the LMS project.
