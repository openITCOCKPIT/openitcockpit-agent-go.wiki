Depending on which mode is choose to operate the openITCOCKPIT Monitoring Agent openITCOCKPIT can actively or passively determine the host state of the monitored device.

## Table of contents
* [Pull Mode](#pull-mode)
* [Push Mode](#push-mode)

## Pull Mode
In Pull Mode, openITCOCKPIT will actively query the status information from the target device. By default this is done by the `OITC_AGENT_ACTIVE` service check. This service gets deployed on each host, that is monitored in pull mode, automatically.
By default openITCOCKPIT will use the default ICMP/Ping (check-host-alive) check to determine the state of the host.

You can also use the openITCOCKPIT Monitoring Agent as host check. To do so, disabe the `OITC_AGENT_ACTIVE` on the corresponding host. **Do not delete the service**! Only disable it.

![Disable Service](https://raw.githubusercontent.com/it-novum/openitcockpit-agent-go/main/docs/images/disable_service.png)

Than change the host template of the host to `openITCOCKPIT Agent - Pull` and refresh your monitoring configuration.

openITCOCKPIT will now use the host check to query the data from the Monitoring Agent. As soon as the Agent does not respond or is not reachable to host will switch into the "Down" state.

### Host template or command is missing

In case of the default templates are missing on your system, you need to create them manually.

#### Command

| Field        | Value                                                                                                                   |
|--------------|-------------------------------------------------------------------------------------------------------------------------|
| Command type | `Host check command`                                                                                                    |
| Name         | `check-host-alive-oitc-agent-pull`                                                                                      |
| Command line | `/opt/openitc/receiver/bin/poller.php poller -H "$HOSTNAME$" -c /opt/openitc/receiver/etc/production.json --host-check` |

#### Host template

| Field                         | Value                                                                               |
|-------------------------------|-------------------------------------------------------------------------------------|
| Template name                 | `openITCOCKPIT Agent - Pull`                                                        |
| Template type                 | `Generic Template`                                                                  |
| Description                   | `Actively monitor a Host via openITCOCKPIT Monitoring Agent operating in Pull Mode` |
| Check period                  | `24x7`                                                                              |
| Enable active checks          | `Yes`                                                                               |
| Check command                 | `check-host-alive-oitc-agent-pull`                                                  |
| Check interval                | `60`                                                                                |
| Retry interval                | `60`                                                                                |
| Max. number of check attempts | `1`                                                                                 |


## Push Mode
