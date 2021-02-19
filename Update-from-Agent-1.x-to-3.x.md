This documentation describes the best practice method of how to update from openITCOCKPIT Monitoring Agent Version 1.x (Python Agent) to Version 3.x (Go Agent).

## macOS

### Uninstall old Agent

Download the latest `openitcockpit-agent-uninstaller-3.x.x-darwin-amd64.pkg` package from the [releases page](https://github.com/it-novum/openitcockpit-agent-go/releases).

Double click on the file to run the graphical uninstaller.

If you prefer you can also use the CLI:
```
sudo installer -pkg openitcockpit-agent-uninstaller-3.x.x-darwin-amd64.pkg -target / -verbose
```

### Install new Agent

Download the latest `openitcockpit-agent-3.x.x-darwin-amd64.pkg` package from the [releases page](https://github.com/it-novum/openitcockpit-agent-go/releases).

Double click on the file to run the graphical installer.

If you prefer you can also use the CLI:
```
sudo installer -pkg openitcockpit-agent-3.x.x-darwin-amd64.pkg -target / -verbose
```
