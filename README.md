# noc-monitoring-infrastructure-lab
Virtualized NOC monitoring environment using Zabbix, Grafana, Ubuntu Server, Windows Server, pfSense, and Discord alerting.

# NOC Monitoring & Infrastructure Lab

A virtualized infrastructure monitoring project built with VMware Workstation, Zabbix, Grafana, Ubuntu Server, Windows Server, and pfSense.

## Project Overview

Designed and deployed a centralized monitoring environment to monitor server performance, network traffic, firewall availability, and infrastructure health.

## Infrastructure

| System | Technology | IP Address |
|--------|------------|------------|
| Monitoring server | Ubuntu Server 24.04 | 192.168.218.158 |
| Windows server | Windows Server 2022 | 192.168.218.182 |
| Firewall | pfSense CE 2.9.2 | 192.168.218.176 |
| Monitoring | Zabbix 7.0 | Ubuntu |
| Visualization | Grafana | Ubuntu |

## Technologies

- VMware Workstation 17 Pro
- Ubuntu Server 24.04
- Windows Server 2022
- pfSense CE 2.9.2
- Zabbix 7.0
- Grafana
- SNMPv2c
- Zabbix Agent
- Discord Webhooks

## Monitoring Features

- CPU, memory, and disk utilization
- Network traffic monitoring
- System uptime and availability
- Firewall WAN and LAN traffic
- SNMP-based firewall monitoring
- Centralized Grafana dashboards

## Alerting

Integrated Zabbix with Discord using webhooks.

Tested:
- Windows Server agent outage and recovery
- Ubuntu Server agent outage and recovery
- pfSense SNMP outage and recovery

All tests successfully generated incident and recovery notifications.

## Architecture Diagram

The diagram below illustrates the lab infrastructure, network connections, monitoring setup, and alerting workflow.

![Infrastructure Architecture](screenshots/Architecture-diagram.png)

## Screenshots

### Ubuntu Server
![Ubuntu Dashboard](screenshots/Ubuntu-Dashboard.png)

### Windows Server
![Windows Dashboard](screenshots/Windows-Dashboard.png)

### pfSense Firewall
![pfSense Dashboard](screenshots/pfSense-Dashboard.png)

## Skills demonstrated

- Infrastructure monitoring
- Linux and Windows Server administration
- Network configuration and troubleshooting
- Firewall and SNMP monitoring
- Dashboard development
- Alerting and incident detection
- Troubleshooting and service recovery
