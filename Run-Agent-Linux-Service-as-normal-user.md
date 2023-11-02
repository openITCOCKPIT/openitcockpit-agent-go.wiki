`systemctl stop openitcockpit-agent.service`

`systemctl edit --full openitcockpit-agent.service`

Hier den Benutzer root durch den nicht privilegierten seiner Wahl "user12345" austauschen.
Im Anschluss die Berechtigungen auf die Agenten Ordner anpassen.

`chown -R user12345: /etc/openitcockpit-agent/`

`chown -R user12345: /var/log/openitcockpit-agent/`

`systemctl start openitcockpit-agent.service`