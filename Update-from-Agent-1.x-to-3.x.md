This documentation describes the best practice method of how to update from openITCOCKPIT Monitoring Agent Version 1.x (Python Agent, EOL) to Version 3.x (Go Agent).

Due to massive technical changes and improvements the update from version 1.x to 3.x isn't that seamless as you are used to it form the openITCOCKPIT ecosystem. Most of the services from Agents that are running in _Pull Mode_ should be fine. Some services like QEMU monitoring have been replaced. Others like support for Fans have been removed.

Agents that are running in _Push Mode_ needs to be removed and re added from scratch.

We apologize for any inconvenience.

## Table of contents
* [Requirements](#requirements)
* [Pull Mode](#pull-mode)
* [Push Mode](#push-mode)
* [Required configuration changes](#required-configuration-changes)
* [Debian and Ubuntu](#debian-and-ubuntu)
* [Red Hat Linux / CentOS / openSUSE](#red-hat-linux--centos--opensuse)
* [Arch Linux](#arch-linux)
* [Windows](#windows)
* [macOS](#macos)
* [Breaking changes](#breaking-changes)

## Requirements
- openITCOCKPIT >= 4.2

## Pull Mode
openITCOCKPIT will automatically update your existing configuration for the openITCOCKPIT Monitoring Agent 3.x. Due to the fact that some checks have changed or got removed you should check for any services in Unknown state.

Resolve services in unknown state
1. Open the drop down menu of the host and click on "openITCOCKPIT Agent discovery" to start the wizard
2. Follow the steps and re add all your services.

## Required configuration changes
Comment out all blank values like `certfile =`, `autossl-csr-file =`, `auth =` and so on in `config.cnf` and `customchecks.cnf`

Also rename `customchecks.cfg` to `customchecks.ini` or comment out the line so the Agent will use the platform specific default path.
```ini
customchecks = /etc/openitcockpit-agent/customchecks.ini
```


## Push Mode
Unfortunately the authentication and authorization method has completely changed and cannot be migrated automatically. There is no real upgrade path for Agents running in _Push Mode_ 😔

Hosts that are running in Push Mode needs to get added to the monitoring System.
1. Uninstall the Agent on the target device
2. Delete all Services that are monitored through the openITCOCKPIT Monitoring Agent
3. Open the drop down menu of the host and click on "openITCOCKPIT Agent discovery" to start the wizard
4. Follow the steps and re add all your services.

## Debian and Ubuntu
Download the latest `openitcockpit-agent_3.x.x_amd64.deb` package from the [releases page](https://github.com/it-novum/openitcockpit-agent-go/releases) and install the package via apt.
```
apt-get install ./openitcockpit-agent_3.x.x_amd64.deb
```

apt will ask you if you want to keep your current configuration files `/etc/openitcockpit-agent/config.ini` and `/etc/openitcockpit-agent/customchecks.ini`. Confirm with `N` or `O` to keep your current configuration.

Please keep in mind to apply the [required configuration changes](#required-configuration-changes).

## Red Hat Linux / CentOS / openSUSE
Download the latest `openitcockpit-agent-3.x.x-1.x86_64.rpm` package from the [releases page](https://github.com/it-novum/openitcockpit-agent-go/releases).

### Uninstall old Agent
```
cp /etc/openitcockpit-agent/config.cnf /etc/openitcockpit-agent/config.cnf.save
cp /etc/openitcockpit-agent/customchecks.cnf /etc/openitcockpit-agent/customchecks.cnf.save

rpm -e openitcockpit-agent
```

### Install new Agent
```
rpm -i openitcockpit-agent-3.x.x-x.x86_64.rpm

mv /etc/openitcockpit-agent/config.cnf.save /etc/openitcockpit-agent/config.ini
mv /etc/openitcockpit-agent/customchecks.cnf.save /etc/openitcockpit-agent/customchecks.ini

systemctl restart openitcockpit-agent
```

Please keep in mind to apply the [required configuration changes](#required-configuration-changes).

## Arch Linux
Download the latest `openitcockpit-agent-3.x.x-1-x86_64.pkg.tar.zst` package from the [releases page](https://github.com/it-novum/openitcockpit-agent-go/releases).

### Uninstall old Agent
```
cp /etc/openitcockpit-agent/config.cnf /etc/openitcockpit-agent/config.cnf.save
cp /etc/openitcockpit-agent/customchecks.cnf /etc/openitcockpit-agent/customchecks.cnf.save

pacman -R openitcockpit-agent
```

### Install new Agent
```
pacman -U openitcockpit-agent-3.x.x-x-x86_64.pkg.tar.zst

mv /etc/openitcockpit-agent/config.cnf.save /etc/openitcockpit-agent/config.ini
mv /etc/openitcockpit-agent/customchecks.cnf.save /etc/openitcockpit-agent/customchecks.ini

systemctl restart openitcockpit-agent
```

Please keep in mind to apply the [required configuration changes](#required-configuration-changes).

## Windows
Download the latest `openitcockpit-agent-3.x.x-amd64.msi` package from the [releases page](https://github.com/it-novum/openitcockpit-agent-go/releases).

Double click on the file to run the graphical installer. The MSI will automatically uninstall any old versions.

Copy old configuration
1. Stop service `openITCOCKPITAgent`
2. Open `C:\Program Files\it-novum\openitcockpit-agent` with Windows Explorer
3. Delete the default `config.ini` and `customchecks.ini`
4. Rename the file `config.cnf` to `config.ini` and `customchecks.cnf` to `customchecks.ini`.
5. Please keep in mind to apply the [required configuration changes](#required-configuration-changes).
6. Start service `openITCOCKPITAgent`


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

## Breaking changes

* The default file extension for the configuration files got changed from `.cnf` to `.ini` to enable highlighting in most editors and to support double click to edit on Windows.


### Breaking checks

The following list of checks have breaking changes and needs to be manually modified or re-created with the new Wizard.


#### Linux / macOS
* Sensor related checks got reimplemented.
  - It's recommended to delete the old Sensor related services and recreated them via the Wizard 
  - Support for Fans got removed
* QEMU got replaced with _libvirt_. All QEMU related services needs to be deleted. Please see [how to enable libvirt support](https://github.com/it-novum/openitcockpit-agent-go/wiki/Build-binary#enable-libvirt-support-linux-only) and recreated the services via the Wizard 
* The Docker checks are using the Docker API now and therefore need to be recreated via the Wizard. Also Docker is now available for Windows.

#### Windows
* System Load / CPU Load on Windows got removed
* Disk drive letters without trailing backslash [#1062](https://github.com/it-novum/openITCOCKPIT/issues/1062)
  - The resolve the issue edit the service and remove the trailing backslash from the `Mountpoint` command argument. E.g.: `C:\` to `C:`
* Windows Event Log Checks
  - Windows Event Log got reimplemented. It's recommended to delete the old Windows Event Log related services and recreated them via the Wizard
* Windows Services - The unique `Service name` is now used to determine if a service is running or not. Agent 1.x used the `Path to executable`.
  - The resolve the issue edit the service and set the _Service name_ for the `Match` command argument.
![Windows Service Name](https://raw.githubusercontent.com/it-novum/openitcockpit-agent-go/main/docs/images/windows_service_name.png)
