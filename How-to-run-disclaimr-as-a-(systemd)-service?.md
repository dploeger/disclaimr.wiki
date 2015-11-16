Since v1.0-rc2 all non-debug messages will be send to syslogs LOG_MAIL facility (usually ending up in /var/log/maillog) which allows us to easily run the milter as a (systemd) daemon without missing anything possible useful.
Furthermore commit 65cbb49 added native systemd support allowing us to run the daemon in notify mode.

### 1. Make sure you have the Python Bindings for systemd installed
e.g. on CentOS/Red Hat
```
yum install systemd-python
```
or Ubuntu/Debian
```
apt-get install systemd-python
```
or the Distro of your choice
```
...whatever it takes to install systemd-python...
```

### 2. Create a new user running the daemon
```
useradd disclaimr
```
> Simply because running as root is not best practice

### 3. Create a new file called disclaimr.service in /usr/lib/systemd/system/ containing
```
[Unit]
Description=Disclaimer (disclaimr) Milter
Before=postfix.target

[Service]
Type=notify
User=disclaimr
WorkingDirectory=/etc/disclaimr
ExecStart=/usr/bin/python /etc/disclaimr/disclaimr.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
Note that the script assumes you have disclaimr in **/etc/disclaimr** but feel free to change this to your needs.

### 4. Enable our newly added service on boot
```
systemctl enable disclaimr
```

### 5. And finally start it
```
systemctl start disclaimr
```
