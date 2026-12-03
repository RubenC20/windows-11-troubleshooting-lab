# Windows 11 Troubleshooting Lab

## Project Overview
This project demonstrates foundational IT support and Windows troubleshooting skills through hands-on exercises performed on a Windows 11 computer.

## Objectives
- Monitor system performance.
- Investigate Windows system warnings.
- Inspect hardware and device drivers.
- Diagnose basic network connectivity and DNS resolution.

## Exercises

### 1. System Performance Monitoring
**Tool:** Windows Task Manager

- CPU usage: 20%
- Memory usage: 63%
- Disk usage: 4%
- Highest CPU process observed: Google Chrome

**Finding:** No obvious performance bottleneck was identified in the observed snapshot.

### 2. Windows Event Log Investigation
**Tool:** Event Viewer

- Log inspected: Windows Logs → System
- Event source: DistributedCOM
- Event ID: 10016
- Severity: Warning

**Finding:** Identified a DCOM Local Activation permissions warning. Recorded the event and considered whether it correlated with a user-facing problem.

### 3. Hardware and Driver Inspection
**Tool:** Device Manager

Devices inspected:
- Intel Iris Plus Graphics
- Intel Wi-Fi 6 AX201
- Realtek Audio

**Finding:** No yellow warning indicators were visible on the inspected devices.

### 4. Network Connectivity Troubleshooting
**Tool:** Windows Command Prompt

Commands practiced:
- `ipconfig`
- `ping`
- `nslookup`
- `tracert`

Results:
- IPv4 address: Private IPv4 address assigned by the network
- Ping to 1.1.1.1: Successful
- Packet loss: 0%
- DNS lookup: Successful
- Traceroute: Some hops did not respond

**Finding:** Basic external IP connectivity and DNS resolution were successful. Some traceroute hops did not respond, which may occur when network devices filter diagnostic traffic.

## Skills Practiced
- Windows 11 troubleshooting
- Task Manager performance monitoring
- Event Viewer investigation
- Hardware and driver inspection
- Basic TCP/IP networking
- DNS troubleshooting
- Command Prompt diagnostics
- Technical documentation

## Conclusion
This project provided hands-on practice with common Windows support tools and basic troubleshooting workflows. It emphasized collecting diagnostic information, interpreting results, documenting findings, and avoiding unnecessary system changes.

**Project type:** Personal IT Support Lab  
**Environment:** Windows 11
