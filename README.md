# Sell-bot server installer

Installs the Sell-bot app on a new **Ubuntu 22.04/24.04** or **Debian 12** server (x86_64).

1. Create a GitHub key with only the `read:packages` permission:
   https://github.com/settings/tokens/new?scopes=read:packages&description=sell-bot%20server
2. Open the server's console (as root) and paste:

```bash
curl -fsSL https://raw.githubusercontent.com/nabimo/sell-bot-installer/main/install.sh | bash -s -- YOUR_GITHUB_KEY
```

3. Open the address it prints (`http://SERVER-IP`) and enter the setup code it shows.
   The panel connects your domain, turns on HTTPS and creates your admin account.

Running the command again is safe: it keeps your settings and data.

This repository only contains the installer script. The app itself is private.
