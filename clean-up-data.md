delete venv
`find . -type d -name '.venv' -prune -exec rm -rf -- {} +`
`find /path/to/folder -type d -name '.venv' -prune -exec rm -rf -- {} +`

Powershell

`Get-ChildItem -Path . -Directory -Filter ".venv" -Recurse -Force |`
    `Select-Object -ExpandProperty FullName`