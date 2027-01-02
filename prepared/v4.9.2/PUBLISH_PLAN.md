# Prepared, not published: Device v4.9.2 build 222 and Mobile v2.9.2 versionCode 42

Do not publish until Travis approves in writing.

Branch rashid/release-b222-prep only. Live main manifests stay on v4.9.1 / mobile v2.9.1.

Device release tag v4.9.2, make_latest true only after assets are uploaded and downloaded back.
Mobile release tag mobile-v2.9.2, make_latest false.

Assets to upload on publish:
- Device: TibiaPocket.ino.bin (2,835,552 bytes, sha256 f7ff0fa52844d004258ded767f965ccbabdb45cc9facc6f983d1c17d5692e82e), version.json, manifest.json, SHA256SUMS.txt
- Do not upload sprites32.bin. sprites_build stays 21, hosted on v4.9.0.
- Mobile: TibiaPocketMobile-v2.9.2.apk (188,210,200 bytes, sha256 0ec901f90eb00b8736077c6c37b8bb15dd323114c2506006efbd5d1475e0b796)

Replace published_at SET_AT_PUBLISH with the real UTC time at publish.

Public fw_size must be 2835552. A cached raw.githubusercontent manifest previously kept 2835632 after the hold-text rebuild and caused Firmware size mismatch. After switching manifests, check both raw main and the latest release version.json asset, and wait out the CDN cache before calling the publish done.

Current live gap: release v4.9.1 has no version.json asset, so https://github.com/tctahy/tibia-pocket-ota/releases/latest/download/version.json returns 404 and handhelds use the raw main fallback. The prepared Device release includes version.json and manifest.json so the primary URL works again.
