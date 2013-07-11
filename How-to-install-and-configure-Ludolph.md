### Installation

1. Get pip 
  * RHEL/CentOS/Scientific/Fedora - make sure you have enabled the epel repository <pre>
yum install python-pip
</pre>
  * Debian/Ubuntu <pre>
apt-get install python-pip
</pre>

1. Install Ludolph
  * RHEL/CentOS/Scientific/Fedora<pre>
python-pip install ludolph
</pre>
  * Debian/Ubuntu <pre>
pip install ludolph
</pre>

1. Download the init script
  * RHEL/CentOS/Scientific/Fedora<pre>
curl -o /etc/init.d/ludolph https://raw.github.com/erigones/Ludolph/master/init.d/ludolph.redhat
chmod +x /etc/init.d/ludolph
</pre>
  * Debian/Ubuntu <pre>
wget -O /etc/init.d/ludolph https://raw.github.com/erigones/Ludolph/master/init.d/ludolph.debian
chmod +x /etc/init.d/ludolph
</pre>

1. Edit the init script, mainly the following variables <pre>
vim /etc/init.d/ludolph
</pre>
  * `USER` - run ludolph under this user. Use the zabbix user if you plan to integrate Ludolph with Zabbix
  * `PIDFILE` - path to pid file. Make sure that `USER` has proper write permissions
  * `DAEMON` - path to the ludolph executable script


### Configuration

1. Download the configuration file
  * RHEL/CentOS/Scientific/Fedora<pre>
curl -o /etc/ludolph.cfg https://raw.github.com/erigones/Ludolph/master/ludolph/ludolph.cfg.example
</pre>
  * Debian/Ubuntu <pre>
wget -O /etc/ludolph.cfg https://raw.github.com/erigones/Ludolph/master/ludolph/ludolph.cfg.example
</pre>

1. Edit the configuration file <pre>
vim /etc/ludolph.cfg
</pre>
  * `daemon = true` # we are going to run Ludolph in daemon mode
  * `username = ludolph@example.com` # use a dedicated jabber account for Ludolph
  * `password = ludolphpassword`
  * You probably want to fill in your jabber ID into the `users` and `admins` configuration variables so nobody (except you) will be able to talk to Ludolph

1. Adjust the configuration file ownership and permissions. Nobody except the user under which Ludolph runs should be able to read it<pre>
chown root:USERgroup /etc/ludolph.cfg
chmod 0640 /etc/ludolph.cfg
</pre>

1. Start Ludolph <pre>
/etc/init.d/ludolph start
</pre>
  * In case of problems, check the `logfile`


***

Check out the [Zabbix integration howto](How to configure Zabbix to work with Ludolph) if you wish to setup zabbix alerting and control it via Ludolph