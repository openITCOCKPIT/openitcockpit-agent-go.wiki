## Table of contents
* [What is the openITCOCKPIT Monitoring Agent](#what-is-the-openitcockpit-monitoring-agent)
* [Communication methods](#communication-methods)
  - [Pull Mode](#pull-mode)
  - [Push Mode](#push-mode)
* [Security concept](#security-concept)

## What is the openITCOCKPIT Monitoring Agent
Based on the programming language Go, the openITCOCKPIT Monitoring Agent is a cross-platform application to gather basic information and metrics about the operating system, running services, programs and sensors.

This involves usage information such as CPU, memory, SWAP or disk usage and IO information about disks and network interfaces.

By default, the system polls new values every 30 seconds. Since the openITCOCKPIT Monitoring Agent does not have to provide historical data, but only the current status of the system, outdated information is regularly overwritten with new information and is not saved.

In order to enable your own checks or the execution of existing Nagios plugins, a configuration file can be used to specify which commands (command or path to an executable file) are to be executed at specific time intervals and with defined timeouts. These checks are called [custom checks](https://github.com/it-novum/openitcockpit-agent-go/wiki/Define-custom-checks).

Using this method, pre existing Naemon, Nagios, Shinken, Icinga 1 and Sensu plugins can be easily integrated into the openITCOCKPIT Monitoring Agent.


The openITCOCKPIT Monitoring Agent is available and tested for Windows (32 and 64 bit), macOS (Intel and Apple Silicon) and the common Linux
 distributions such as Debian, Ubuntu, Red Hat Linux, CentOS, SLES and openSUSE (amd64 and arm64).

Please visit the [release page](https://github.com/it-novum/openitcockpit-agent-go/releases) to download the latest or older versions.

## Communication methods
The openITCOCKPIT Monitoring Agent can operate in Pull or Push Mode. By default the communication is encrypted by TLS and transferred via HTTPS. You don't have to manually create TLS certificates openITCOCKPIT will take care of this.

### Pull Mode
Pull mode is the recommended and the most common used type of monitoring. In Pull Mode, the openITCOCKPIT Monitoring Agent will start a web server on port `3333`. 

The openITCOCKPIT Monitoring Server will query the Agent every 60 seconds and process all check results.

Communication way: `openITCOCKPIT Monitoring Server => openITCOCKPIT Monitoring Agent (HTTPS)`

### Push Mode
In Push Mode, the openITCOCKPIT Monitoring Agent will push the check results every 60 seconds to the openITCOCKPIT Monitoring Server. The Push Mode is neat whenever the openITCOCKPIT Monitoring Server is not able to reach the target device like in an NAT or cloud based environment.

By default, the connections gets secured by HTTPS with self-signed certificates.
We recommend to use valid certificates like from [Let’s Encrypt](https://letsencrypt.org/) for this use case, but it is not required.

The Agent's in-build web server is disabled in Push mode. You can enable it via the [config.ini](https://github.com/it-novum/openitcockpit-agent-go/blob/main/example/config_example.ini#L139-L142) if you like.

Communication way: `openITCOCKPIT Monitoring Agent => openITCOCKPIT Monitoring Server (HTTPS)`

## Security concept
