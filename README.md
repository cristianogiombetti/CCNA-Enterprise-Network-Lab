# CCNA-Enterprise-Network-Lab
Cisco CCNA hands-on networking project using Packet Tracer
Cisco CCNA - Basic Device Security Lab
Overview
This lab demonstrates the implementation of basic Cisco IOS security measures to protect administrative access to a network device.

Objectives
The goal of this lab was to secure a Cisco device by configuring privileged access protection and ensuring configuration persistence after a reload.

Topology
1 Cisco Router
1 Administrator PC
Tasks Performed
1. Configure an Enable Password
Configured an enable password to control access to Privileged EXEC mode.

2. Configure an Enable Secret
Configured an enable secret password to provide encrypted protection for privileged access.

3. Verify Privileged Access
Tested access to Privileged EXEC mode to confirm that authentication was working correctly.

4. Save Configuration
Saved the running configuration to startup configuration using:

copy running-config startup-config
5. Verify Configuration
Verified that the security settings were successfully stored and ready to survive a device reboot.

Verification Commands
show running-config
show startup-config
Skills Demonstrated
Cisco IOS CLI
Basic Device Hardening
Privileged EXEC Security
Configuration Management
Verification and Troubleshooting
Files Included
Basic Device Security.pkt
Topology Screenshot
Configuration Verification Screenshots
Technologies
Cisco IOS
Cisco Packet Tracer
