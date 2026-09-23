# stremio-data-template

Public default data folder for stremio-compose.

Default `data/` folder for
[stremio-compose](https://github.com/intisy-compose/stremio-compose), so a fresh
`git clone --recursive` runs out of the box.

It is mounted at `data/`: `stremio/` is the streaming server's home and `tailscale/` the
sidecar's node state. Commit `stremio/server-settings.json` to keep your server settings; the
stream cache, downloads and the tailscale node identity (a secret) are gitignored. The server
writes its default settings on first start.

## Use your own data

Fork or replace this repo, then point the folder at it from the stremio-compose checkout:

```powershell
.\docker-compose.ps1 data use <owner/repo[@ref]>   # your own data repo, optionally a branch
.\docker-compose.ps1 data use                      # back to this template
```

Commit configuration, not runtime state.

## License

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
