* Stop/start/restart services

```
$ systemctl status contrail-api
$ systemctl stop contrail-api
$ systemctl restart contrail-api

```
* See stdout/stderr output from services

Systemd log stdout and stderror for all services to journal

```
$ journalctl -u contrail-api

```
* Systemd service file location

systemd service files are located in /etc/systemd/system/ directory. Some of the system services are also there in /lib/systemd/system/ directory.

