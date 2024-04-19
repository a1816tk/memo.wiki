```bash
Invoke-WebRequest "https://download.docker.com/components/engine/windows-server/cs-1.13/docker.zip" -OutFile "docker.zip"
Expand-Archive docker.zip -DestinationPath $env:ProgramFiles
$env:path += ";C:\Program Files\docker"
```