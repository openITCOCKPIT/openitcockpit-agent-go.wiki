This documentation describes the best practice method of how to update from openITCOCKPIT Monitoring Agent Version 1.x (Python Agent) to Version 3.x (Go Agent).

## Table of contents
* [Debian and Ubuntu](#debian-and-ubuntu)
* [Red Hat Linux / CentOS / openSUSE](#red-hat-linux--centos--opensuse)
* [Arch Linux](#arch-linux)
* [Windows](#windows)
* [macOS](#macos)

## Debian and Ubuntu
Download the latest `openitcockpit-agent_3.x.x_amd64.deb` package from the [releases page](https://github.com/it-novum/openitcockpit-agent-go/releases) and install the package via apt.
```
apt-get install ./openitcockpit-agent_3.x.x_amd64.deb
```

apt will ask you if you want to keep your current configuration files `/etc/openitcockpit-agent/config.ini` and `/etc/openitcockpit-agent/customchecks.ini`. Confirm with `N` or `O` to keep your current configuration.

## Red Hat Linux / CentOS / openSUSE
Download the latest `openitcockpit-agent-3.x.x-1.x86_64.rpm` package from the [releases page](https://github.com/it-novum/openitcockpit-agent-go/releases).

### Uninstall old Agent
```
rpm -e openitcockpit-agent
```

### Install new Agent
```
rpm -i openitcockpit-agent-3.x.x-x.x86_64.rpm
```

Copy old configuration
```
mv /etc/openitcockpit-agent/config.cnf.rpmsave /etc/openitcockpit-agent/config.ini
systemctl restart openitcockpit-agent
```

## Arch Linux
Download the latest `openitcockpit-agent-3.x.x-1-x86_64.pkg.tar.zst` package from the [releases page](https://github.com/it-novum/openitcockpit-agent-go/releases).

### Uninstall old Agent
```
sudo pacman -R openitcockpit-agent
```

### Install new Agent
```
sudo pacman -U openitcockpit-agent-3.x.x-x-x86_64.pkg.tar.zst
```

## Windows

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
