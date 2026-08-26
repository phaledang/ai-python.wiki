delete venv
`find . -type d -name '.venv' -prune -exec rm -rf -- {} +`
`find /path/to/folder -type d -name '.venv' -prune -exec rm -rf -- {} +`

Powershell

`Get-ChildItem -Path . -Directory -Filter ".venv" -Recurse -Force |`
    `Select-Object -ExpandProperty FullName`

## Run on ubuntu then wsl --shutdown
```
# Clear downloaded APT packages
sudo apt clean

# Remove temporary files older than 7 days
sudo find /tmp -xdev -mindepth 1 -mtime +7 -delete

# Reduce system logs to the last 7 days
sudo journalctl --vacuum-time=7d

# Remove packages no longer needed
sudo apt autoremove --purge


sudo find /tmp -type f -atime +10 -delete
```