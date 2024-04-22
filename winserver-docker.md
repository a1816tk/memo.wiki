```bash
Invoke-WebRequest "https://download.docker.com/components/engine/windows-server/cs-1.13/docker.zip" -OutFile "docker.zip"
Expand-Archive docker.zip -DestinationPath $env:ProgramFiles
$env:path += ";C:\Program Files\docker"
```

```bash
tar -zxvf WordSonarPackage_1_0.tar.gz
tar -zxvf WordSonarPackage_1_2.tar.gz
tar -zxvf WordSonarPackage_redhat.tar.gz
```

Invoke-WebRequest -UseBasicParsing "https://raw.githubusercontent.com/microsoft/Windows-Containers/Main/helpful_tools/Install-DockerCE/install-docker-ce.ps1" -o install-docker-ce.ps1
.\install-docker-ce.ps1

Install-WindowsFeature -Name Hyper-V, Containers -IncludeManagementTools -Restart

Invoke-WebRequest https://dl.bintray.com/docker-compose/master/docker-compose-Windows-x86_64.exe -UseBasicParsing -OutFile $env:ProgramFiles\docker\docker-compose.exe

Invoke-WebRequest "https://github.com/docker/compose/releases/download/v2.15.1/docker-compose-Windows-x86_64.exe" -UseBasicParsing -OutFile "$env:ProgramFiles\docker\docker-compose.exe"Invoke-WebRequest "https://github.com/docker/compose/releases/download/v2.15.1/docker-compose-Windows-x86_64.exe" -UseBasicParsing -OutFile "$env:ProgramFiles\docker\docker-compose.exe"

Enable Hyper-V using PowerShell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All

Install-WindowsFeature -Name Hyper-V, Containers -IncludeManagementTools -Restart

https://dl.bintray.com/docker-compose/master/docker-compose-Windows-x86_64.exe
