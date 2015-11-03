Since v1.0-rc2 all non-debug messages will be send to syslogs LOG_MAIL facility (usually ending up in /var/log/maillog) which allows us to easily run the milter as a (systemd) daemon without missing anything possible useful.

### 1. Create a new user running the daemon
```
useradd disclaimr
```
simply because running as root is not best practice

### 2. Create a new file called disclaimr.service in /usr/lib/systemd/system/ containing
```
[Unit]
Description=Disclaimer (disclaimr) Milter
After=network.target nss-lookup.target syslog.target

[Service]
Type=simple
User=disclaimr
Group=disclaimr
WorkingDirectory=/etc/disclaimr
ExecStart=/usr/bin/python /etc/disclaimr/disclaimr.py
ExecStop=/usr/bin/kill -s TERM $MAINPID
StandardOutput=syslog
StandardError=syslog
Restart=always

[Install]
WantedBy=multi-user.target
```
Note that the script assumes you have disclaimr in **/etc** but feel free to change this to your needs.

### 3. Enable our newly added service on boot
```
systemctl enable disclaimr
```

### 4. And finally start it
```
systemctl start disclaimr
```
