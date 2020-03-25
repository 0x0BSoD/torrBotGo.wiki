## CentOS >7

Install the transmission-daemon. 

Currently i'am use this, from [epel](https://dl.fedoraproject.org/pub/epel/8/Everything/x86_64/Packages/t/transmission-daemon-2.94-7.el8.x86_64.rpm) repo

```
yum install epel-release
yum install transmission-daemon
systemctl stop transmission-daemon 
```

Check is daemon not running and edit conifg file placed on this path `/var/lib/transmission/.config/transmission-daemon/settings.json`
```
systemctl status transmission-daemon 
vim /var/lib/transmission/.config/transmission-daemon/settings.json
```

In it config need to check and change this lines
```
...
    "rpc-authentication-required": true, // by default its false
    "rpc-enabled": true,
    "rpc-password": "PASSWORD",         // add this line if it amend
    "rpc-port": 9091,
    "rpc-url": "/transmission/",
    "rpc-username": "USER",        
    "rpc-whitelist": "0.0.0.0",        // by default it 120.0.0.1
    "rpc-whitelist-enabled": false,

...
```
 `"rpc-whitelist": "0.0.0.0"` mean you can connect from any IP, you can enter only your home network 

Allow connecting to port 9091
```
firewall-cmd --zone=public --add-port=9091/tcp --permanent
firewall-cmd --reload
```

Start daemon and check it working propertly
```
systemctl start transmission-daemon 
systemctl status transmission-daemon 
```

Open in browser http://SERVER_IP:9091/transmission/web/

For debugging you can run `transmission-daemon -f -g /var/lib/transmission/.config/transmission-daemon`