Network Intrusion Detection System (NIDS) Using Suricata

1. Project Overview

This project focuses on building and configuring a Network Intrusion Detection System (NIDS) using Suricata on Kali Linux.

The system monitors network traffic, identifies specific network activities and generates alerts based on custom detection rules.

The project demonstrates practical network monitoring and intrusion detection through ICMP, TCP and HTTP traffic analysis.

2. Features

Real-time network traffic monitoring.

Custom ICMP detection rules.

TCP SYN packet detection.

HTTP GET request detection.

Automated security alert generation.

Network event logging using EVE JSON.

Customizable Suricata detection rules.

3. Technologies Used

Kali Linux: Operating system.

Suricata 8.0.8: Network intrusion detection engine.

VMware Workstation: Virtualization platform.

Python HTTP Server: Generates HTTP traffic for testing.

Linux Terminal: System configuration and administration.

TCPdump: Network packet inspection.

EVE JSON: Security event logging format.

4. Installation

Install Kali Linux in VMware Workstation.

Install Suricata:

sudo apt update
sudo apt install suricata -y
Identify the network interface used for monitoring:

ip -4 addr
Configure Suricata to monitor the correct network interface.

Create custom detection rules in local.rules.

Ensure local.rules is included in the Suricata configuration.

Validate the configuration:

sudo suricata -T -c /etc/suricata/suricata.yaml

Restart Suricata:

sudo systemctl restart suricata

5. Usage

Start the Suricata service:

sudo systemctl start suricata

Monitor generated alerts:

sudo tail -f /var/log/suricata/fast.log

Generate ICMP traffic from the testing machine:

ping -c 4 <IDS-IP>

Generate TCP traffic using Netcat:

nc -vz <IDS-IP> 8000

Start a Python HTTP server on the IDS machine:

python3 -m http.server 8000 --bind 0.0.0.0

Generate HTTP traffic from the testing machine:

curl http://<IDS-IP>:8000

Observe the corresponding alerts in Suricata logs.

6. Challenges Faced

Identifying the correct network interface for traffic monitoring.

Locating and configuring Suricata rule directories.

Creating and integrating custom detection rules.

Troubleshooting file paths and directory permissions.

Ensuring network traffic reached the monitoring interface.

Verifying that custom rules generated the expected alerts.

7. Author

Olabamiji Muiz Olakunle
