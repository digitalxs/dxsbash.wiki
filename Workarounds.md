# Problems on Reinstall

If you have to reinstall dxsbash, and you want to clean up things a bit:
* Remove **dxsbash** and **linuxtoolbox** directories from your home folder:
 `rm -Rf ~/dxsbash && rm -Rf ~/linuxtoolbox`
* On Konsole, go to Settings > Manage Profiles and put Built-in [Read-only] as default and remove DXSBash profile, and then close Konsole.
* Procede to [uninstall](https://github.com/digitalxs/dxsbash/wiki#uninstall)
* Procede to [Installation](https://github.com/digitalxs/dxsbash/wiki/Installation).

# Installation on Fedora
DXSBash was entensively tested on Debian 12, on Fedora the support is partial and i put as a starter so someone else can work on it. Fork it!

# Cleanup script
You can find a script inside ~/dxsbash/clean.sh
You'll need to forcibly to give permissions manually for the script to execute (for security reasons):
`chmod +x ~/dxsbash/clean.sh`
`cd ~/dxsbash`
`./clean.sh`