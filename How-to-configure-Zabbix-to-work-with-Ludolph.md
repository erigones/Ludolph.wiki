First, make sure you have got your [Ludolph bot up and running](How to install and configure Ludolph)

***

### Zabbix configuration

1. Create a new zabbix user dedicated for Ludolph in `Administration -> Users -> Create user`
 * Unfortunately the user has to be a _Zabbix Super Admin_ (i.e. to be able to control maintenance periods)
 * The user can and should have disabled access to the frontend

1. Create new media type in `Administration -> Media types -> Create media type`
 * Name: Ludolph
 * Type: _Script_
 * Script name: ludolph.sh

1. Create ludolph.sh alert script in your _AlertScriptsPath_ with following content
```
#!/bin/sh

JID=${1}
shift
TXT=$(echo ${@} | sed 's/|\?\*UNKNOWN\*|\?//g')

if [ -p /tmp/ludolph.msg ]; then
	echo "${JID};${TXT}" > /tmp/ludolph.msg
fi
```
 * Set execute bit on the script: `chmod +x <AlertScriptsPath>/ludolph.sh`

1. Add Ludolph media to your user in `Administration -> Users` with `Send to` variable set to your jabber ID

1. Add/Modify Zabbix actions in `Configuration -> Actions` 

### Ludolph configuration

1. Check the monitoring pipe file configuration in `/etc/ludolph.cfg`. The zabbix user should be able to write into to `pipe_file`
```
pipe_file = /tmp/ludolph.msg
pipe_mode = 0600
```

1. Uncoment the zabbix plugin configuration in `/etc/ludolph.cfg` and configure the zabbix server and zabbix user credentials
```
[zabbix]
# Zabbix server URI
server = https://zabbix.example.com/zabbix

# Zabbix credentials
username = ludolph
password = ludolph_zabbix_password
```

1. Restart Ludolph
```
/etc/init.d/ludolph restart
```
  * In case of problems, check the `logfile`