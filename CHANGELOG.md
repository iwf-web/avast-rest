# Changelog

`1.0.8` (2026-12-01)
- fix: signature age for `/healthcheck` now uses the newest entry in `defs/` (stream updates create `defs/<VPS>_stream` directories without touching `aswdefs.ini`)
- fix: base image packages are upgraded during build (Trivy: fixed CVEs in libpam, libzstd1, zlib1g)
- remove unneeded `gnupg` package from the image
- update GO version to 1.27.*

`1.0.7` (2026-11-26)
- fix: signature age for `/healthcheck` is now taken from `defs/aswdefs.ini` (the mtime of the VDF directory was not updated by `vpsupdate`)
- add `/healthz` liveness endpoint (daemon reachable, ignores signature age)
- fix: the Avast daemon is now restarted automatically when it exits/crashes
- remove redundant SIGHUP after `vpsupdate` (the script already reloads the daemon)

`1.0.6` (2026-07-03)
- generalize GO version to 1.26.*

- `1.0.5` (2026-07-24)
- generalize GO version to 1.26.*

`1.0.4` (2026-07-10)
- update GO version due to security vulnerability 

`1.0.3` (2026-05-11)
- better ERROR output handling
 
`1.0.2` (2026-04-17)
- update GO version due to security vulnerability

`1.0.1` (2026-04-17)
- add Abraxas Proxy cert

`1.0.0` (2026-03-26)
- initial version

