# Device file

No Widevine `.wvd` device file is bundled with `ramdl`.

Callers must supply their own `.wvd` device bytes at runtime via
`AppleMusicDownloader::set_widevine_device(&bytes)`.
