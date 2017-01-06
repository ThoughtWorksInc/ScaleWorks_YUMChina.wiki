# Step 1 – Add Required Repository

Before installing Zabbix Agent, first configure zabbix yum repository using following commands as per your required version and operating system.


    CentOS/RHEL 7:
    $ rpm -Uvh http://repo.zabbix.com/zabbix/3.0/rhel/7/x86_64/zabbix-release-3.0-1.el7.noarch.rpm

    CentOS/RHEL 6:
    $ rpm -Uvh http://repo.zabbix.com/zabbix/3.0/rhel/6/x86_64/zabbix-release-3.0-1.el6.noarch.rpm

# Step 2 – Install Zabbix Agent

After installing yum repository packages in our system. Now use following command to install Zabbix agent on your Linux system.

    $ yum install zabbix-agent

# Step 3 – Edit Zabbix Agent Configuration

As zabbix agent has been successfully installed on our remote system. Now we just need to configure zabbix agent by adding zabbix server ip in its configuration file /etc/zabbix/zabbix_agentd.conf

     ServerActive=<zabbix server ip/zabbix proxy ip>
     Server=<same as ServerActive>
     Hostname=<Hostname>

# Step 4 – Restarting Zabbix Agent

After adding zabbix server ip in configuration file, now restart agent service using below command.

    $ service zabbix-agent restart

To start and stop zabbix-agent service anytime use following commands.

    $ service zabbix-agent start
    $ service zabbix-agent stop

Please refer to [discovery/auto-registration]() to enable the monitoring with the agent.

