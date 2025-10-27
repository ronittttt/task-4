# task-4
FIREWALL CONFIGURATION AND TESTING GUIDE

This guide explains how to configure, test, and remove firewall rules on Windows and Linux. The example blocks inbound traffic on port 23 (Telnet), tests the block, allows SSH on port 22 (for Linux), and restores the original state afterward.

Steps Overview:

Open the firewall configuration tool.

List the current firewall rules.

Add a rule to block inbound traffic on port 23.

Test the rule locally or remotely.

Add a rule to allow SSH (port 22) if using Linux.

Remove the test block rule.

Document all commands used.

Summarize how the firewall filters traffic.

WINDOWS STEPS

Open Windows Defender Firewall with Advanced Security.

Go to “Inbound Rules” and click “New Rule.”

Choose “Port” and click Next.

Select “TCP” and enter 23 for the specific local port, then click Next.

Choose “Block the connection,” click Next.

Apply the rule to all profiles (Domain, Private, Public), click Next.

Name it “Block Telnet (port 23)” and click Finish.

To do this using PowerShell:
New-NetFirewallRule -DisplayName "Block Telnet (port 23)" -Direction Inbound -LocalPort 23 -Protocol TCP -Action Block

To view the rule:
Get-NetFirewallRule | Where-Object DisplayName -Like "Telnet"

To test the rule:
Test-NetConnection -ComputerName localhost -Port 23
If the test shows “TcpTestSucceeded: False”, the port is successfully blocked.

To remove the rule:
Remove-NetFirewallRule -DisplayName "Block Telnet (port 23)"

LINUX (UFW) STEPS

Check current firewall rules:
sudo ufw status numbered

Allow SSH first (important if you’re using a remote server):
sudo ufw allow 22/tcp

Block inbound traffic on port 23:
sudo ufw deny 23/tcp

Test the rule:
nc -vz localhost 23
or
telnet localhost 23
If the connection is refused or filtered, the rule is working.

Remove the test rule:
sudo ufw delete deny 23/tcp
or if using numbered rules:
sudo ufw status numbered
sudo ufw delete <rule-number>

OPTIONAL (IPTABLES)

To add a temporary rule:
sudo iptables -A INPUT -p tcp --dport 23 -j DROP

To view rules:
sudo iptables -L -n --line-numbers

To remove the rule:
sudo iptables -D INPUT -p tcp --dport 23 -j DROP

HOW A FIREWALL FILTERS TRAFFIC

A firewall inspects each network packet and decides whether to allow or block it based on rules.
Rules are defined by criteria such as source IP, destination IP, port number, and protocol.
Each incoming or outgoing packet is compared against these rules.
If a packet matches a “block” rule, it is denied; if it matches an “allow” rule, it passes through.
Modern firewalls are stateful, meaning they can track active connections and automatically allow return traffic for those connections.
