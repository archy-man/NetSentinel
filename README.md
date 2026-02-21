# NetSentinel: High Availability & Secure Enterprise Network

## Overview
NetSentinel is an enterprise-grade network topology designed and simulated in Cisco Packet Tracer. The project integrates traditional network engineering with NetDevOps principles to create a self-healing, secure, and monitored campus infrastructure. 

## Key Features
* **Automated Failover (HA Routing):** Utilizes Cisco IOS Floating Static Routes. The core router automatically shifts traffic from the primary WAN link to a standby link (using Administrative Distance manipulation) upon detecting physical layer failures, ensuring zero-downtime connectivity.
* **NetDevOps Web Monitoring:** Features a custom HTML/CSS dark-mode dashboard hosted on an internal server (`192.168.1.10`). The dashboard provides visual confirmation of the routing logic, target destinations, and active pathways.
* **Modern Campus WLAN & DHCP:** Includes a centralized DHCP server on the core router handling dynamic IP addressing for wired and wireless campus devices, with explicit exclusions to protect static server infrastructure.
* **Infrastructure Security:** The management plane is hardened using standard Access Control Lists (ACLs). Remote administration via Telnet is strictly restricted to a single dedicated IT Administrator workstation (`192.168.1.20`), blocking all unauthorized campus traffic.

## Repository Contents
* `index.html`: The frontend source code for the NetSentinel NOC Dashboard.
* `R1-CORE_config.txt`: The master Cisco IOS CLI configuration script for routing, DHCP, and security.
* `NetSentinel_Topology.pkt`: (Upload your Packet Tracer `.pkt` file here!)

## Technologies Used
* Cisco Packet Tracer (2911 Routers, 2960 Switches, APs)
* Cisco IOS CLI
* HTML5 / CSS3