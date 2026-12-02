# njMule Unraid templates

[![CI](https://github.com/njMule/unraid-templates/actions/workflows/ci.yml/badge.svg)](https://github.com/njMule/unraid-templates/actions/workflows/ci.yml)

Official [Unraid](https://unraid.net) Docker template for [njMule](https://njmule.github.io/njMule/), using `ghcr.io/njmule/njmule`.

## Setup on Unraid

1. Create the appdata folder and a password file for the web interface (at least 8 characters on the first line), owned by `nobody:users` (`99:100`):

   ```bash
   mkdir -p /mnt/user/appdata/njmule /mnt/user/downloads/njmule
   printf '%s\n' 'your-webui-password' > /mnt/user/appdata/njmule/webui_password.txt
   chown -R 99:100 /mnt/user/appdata/njmule /mnt/user/downloads/njmule
   ```

2. Add the template in Unraid (via Community Applications once listed, or by placing `templates/njmule.xml` in `/boot/config/plugins/dockerMan/templates-user/`).
3. Open `http://<unraid-ip>:4711/` and log in with the password from `webui_password.txt`.

See the [Docker guide](https://njmule.github.io/njMule/docs/getting-started/install-docker) for reverse proxy options (`--webui-host`, `--webui-proxy`), read-only guest access and High ID port forwarding.
