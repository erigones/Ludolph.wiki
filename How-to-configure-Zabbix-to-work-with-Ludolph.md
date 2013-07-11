First, make sure you have got your [Ludolph bot up and running](How to install and configure Ludolph)

***

### Zabbix configuration

### Ludolph configuration

1. Check the monitoring pipe file configuration in `/etc/ludolph.cfg`. The zabbix user should be able to write into to `pipe_file` <pre>
pipe_file = /tmp/ludolph.msg
pipe_mode = 0600
</pre>

1. Uncoment the zabbix plugin configuration in `/etc/ludolph.cfg` and configure the zabbix server and zabbix user credentials <pre>
[zabbix]
server = https://zabbix.example.com/zabbix
username = ludolph
password = ludolph_zabbix_password
</pre>

1. Restart Ludolph <pre>
/etc/init.d/ludolph restart
</pre>
  * In case of problems, check the `logfile`