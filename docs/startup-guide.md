## NOC Project - Startup
1. Start VMware machines (in this order):
1. pfSense
2. Ubuntu Server (noc-server)
3. Windows Server 2022
2. Ubuntu Server - run these commands:
- sudo systemctl start mariadb
- sudo systemctl start zabbix-server
- sudo systemctl start zabbix-agent
- sudo systemctl start grafana-server
3. Windows Server 2022 - PowerShell as Administrator:
- Start-Service "Zabbix Agent 2"
4. Open Grafana:
- http://192.168.218.158:3000
Check your dashboards.


## NOC Lab Startup & Troubleshooting Cheat Sheet for both Windows and Ubuntu.
Windows Server 2022 (PowerShell – Administrator)
- Start-Service "Zabbix Agent 2"
- Get-Service "Zabbix Agent 2"
- Restart-Service "Zabbix Agent 2"


Ubuntu Server 24.04 (Terminal)
- sudo systemctl start zabbix-server
- sudo systemctl start zabbix-agent
- sudo systemctl start grafana-server
- sudo systemctl start mariadb


Check status:
- sudo systemctl status zabbix-server
- sudo systemctl status zabbix-agent
- sudo systemctl status grafana-server
- sudo systemctl status mariadb


Restart:
- sudo systemctl restart zabbix-server
- sudo systemctl restart zabbix-agent
- sudo systemctl restart grafana-server
- sudo systemctl restart mariadb

Enable automatic startup:
- sudo systemctl enable mariadb zabbix-server zabbix-agent grafana-server


Also remember: Start your VMware virtual machines and pfSense before expecting monitoring to work. mariabd/MySQL should also be running for Zabbix.
