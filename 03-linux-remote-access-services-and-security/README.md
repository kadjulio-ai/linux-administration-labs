# Lab 03 — Linux Remote Access, Services and Security

## Overview

This lab explores essential Linux server administration tasks, focusing on service management, process monitoring, remote access, firewall configuration, network diagnostics, and log analysis.

The practical exercises were performed on Ubuntu Server 24.04 running in Oracle VirtualBox.

## Objectives

- Manage Linux services using `systemctl`.
- Monitor and control processes.
- Install and configure OpenSSH Server.
- Establish remote connections using SSH.
- Configure a firewall using UFW.
- Inspect network interfaces, routes, ports, and connections.
- Perform connectivity tests and network diagnostics.
- Analyze system logs for troubleshooting and security monitoring.

---

## 1. Service Management with systemctl

Linux services are background processes that provide essential system functions. They are commonly managed using `systemctl`, the command-line interface for systemd.

### 1.1 Listing services

```bash
systemctl list-units --type=service
```

To display only running services:

```bash
systemctl list-units --type=service --state=running
```
![Displaying only running services](screenshots/service-status-running.png)


### 1.2 Inspecting service status

```bash
systemctl status cron
systemctl status dbus
```

![Cron scheduler status](screenshots/service-status-cron.png)


The commands were used to investigate service states and identify their characteristics.

Important status fields:

- **Loaded:** indicates whether the service configuration has been loaded.
- **Active:** indicates whether the service is currently running.
- **Enabled:** indicates whether the service is configured to start automatically during boot.
- **Static:** indicates that a service does not have a conventional enablement configuration and may be activated through dependencies or other mechanisms.

### 1.3 Inspecting service properties

```bash
systemctl show cron -p ActiveState -p SubState -p UnitFileState
```

![Cron service properties](screenshots/service-status-cron-p.png)

Observed output:

```text
ActiveState=active
SubState=running
UnitFileState=enabled
```

### 1.4 Testing service lifecycle operations

A temporary service was created to practice service management without modifying critical system services.

Start a temporary service:

```bash
sudo systemd-run --unit=lab03-test sleep infinity
```

Check its status:

```bash
systemctl status lab03-test
```

Restart the service:

```bash
sudo systemctl restart lab03-test
```

Stop the service:

```bash
sudo systemctl stop lab03-test
```

Verify its final state:

```bash
systemctl status lab03-test
```

Check its logs:

```bash
journaltl -u lab03-test --no-pager
```

![Service log](screenshots/serv-manag-journalctl-lab.png)

**Key concepts:** `start`, `stop`, `restart`, `enable`, and `disable` perform different service management operations. Stopping a service does not necessarily disable its automatic startup.

---

## 2. Process Management

Processes are running instances of programs. Linux provides several commands to inspect, monitor, and control them.

### 2.1 Listing processes

```bash
ps
```

Display detailed process information:

```bash
ps aux
```

Some important fields include:

- USER: process owner.
- PID: process identifier.
- %CPU: CPU usage.
- %MEM: memory usage.
- STAT: process state.
- COMMAND: executed command.

### 2.2 Monitoring system activity

```bash
top
```
![Monitoring system activity](screenshots/proc-manag-top.png)

The `top` utility provides real-time information about processes and system resource usage.

The `M` key sorts processes by memory usage. Press `q` to exit.

### 2.3 Finding specific processes

```bash
pgrep -a sleep
```

This command searches for processes named `sleep` and displays their PIDs and command lines.

### 2.4 Inspecting process relationships

```bash
ps -o user,pid,ppid,stat,cmd -C sleep
```

The command displays the process owner, PID, parent process ID (PPID), state, and command.

```bash
pstree -p 912
```
![Process tree and PIDs for process 912](screenshots/proc-manag-pstree.png)

This command displays the process hierarchy, including parent and child processes.

### 2.5 Terminating a process

A background process was started for testing:

```bash
sleep infinity &
```

After identifying its PID, it was terminated using:

```bash
kill <PID>
```
![Monitoring and terminating processes by PID](screenshots/proc-manag-pgrep-ps-kill.png)

The default `kill` signal is SIGTERM, which requests a process to terminate gracefully.

**Key concepts:** PID, PPID, foreground and background processes, process hierarchy, and process termination.

---

## 3. SSH Remote Access

SSH (Secure Shell) is a network protocol used to access and manage remote systems securely.

### 3.1 Installing OpenSSH Server

Initially, only the OpenSSH client was installed.

The server package was installed using:

```bash
sudo apt install openssh-server
```

### 3.2 Starting and enabling SSH

Check the service status:

```bash
sudo systemctl status ssh
```
![SSH status](screenshots/ssh-active.png)

Start the service:

```bash
sudo systemctl start ssh
```

Enable automatic startup:

```bash
sudo systemctl enable ssh
```

Verify the configuration:

```bash
systemctl is-enabled ssh
```

The service was confirmed to be active and enabled.

### 3.3 Configuring VirtualBox port forwarding

The virtual machine was configured using NAT networking.

A port forwarding rule was created:

| Setting | Value |
|---|---|
| Protocol | TCP |
| Host port | 2222 |
| Guest IP | 10.0.2.15 |
| Guest port | 22 |

This configuration forwards connections from the Windows host's port 2222 to the Ubuntu virtual machine's SSH port 22.

### 3.4 Connecting from Windows

From Windows PowerShell:

```powershell
ssh -p 2222 kate@localhost
```
![SSH connection on custom port 2222 in Windows PowerShell](screenshots/ssh-powershell.png)
The connection was successfully established.

**Key concepts:** SSH server, remote administration, TCP port forwarding, NAT networking, and authentication.

---

## 4. Firewall Configuration with UFW

UFW (Uncomplicated Firewall) is a simplified interface for managing firewall rules on Linux.

### 4.1 Checking firewall status

```bash
sudo ufw status verbose
```

Initially, the firewall was inactive.

### 4.2 Allowing SSH connections

Before enabling the firewall, an SSH rule was added:

```bash
sudo ufw allow 22/tcp
```

This rule allows incoming TCP connections to port 22.

### 4.3 Enabling UFW

```bash
sudo ufw enable
```

The firewall was successfully activated.

### 4.4 Verifying firewall rules

```bash
sudo ufw status verbose
```

Observed configuration:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
```

The SSH rule was confirmed for both IPv4 and IPv6:

```text
22/tcp       ALLOW IN    Anywhere
22/tcp (v6)  ALLOW IN    Anywhere (v6)
```
![Checking firewall status](screenshots/ufw-status-verbose.png)

The numbered rules can be displayed with:

```bash
sudo ufw status numbered
```

To inspect the rules added through UFW:

```bash
sudo ufw show added
```

### 4.5 Understanding firewall policies

- **Deny incoming:** blocks incoming connections by default unless explicitly allowed.
- **Allow outgoing:** permits outgoing connections by default.
- **Disabled routed:** routed traffic is not enabled by the default UFW policy.

The firewall configuration was tested by reconnecting to the Ubuntu server through SSH after activation.

**Key concepts:** firewall policies, incoming and outgoing traffic, TCP ports, IPv4, IPv6, and access control.

---

## 5. Network Connectivity and Diagnostics

This section explores basic network troubleshooting commands.

### 5.1 Testing IP connectivity with ping

```bash
ping -c 4 8.8.8.8
```

The test successfully transmitted and received all four packets, with no packet loss.

The `-c 4` parameter limits the test to four requests.

### 5.2 Testing DNS resolution

```bash
ping -c 4 google.com
```
![Testing IP conectivity and DNS resolution](screenshots/ping-icmp-dns.png)

The test was also successful, with no packet loss.

Unlike the previous test, this command requires DNS resolution to translate the domain name into an IP address.

### 5.3 Inspecting network interfaces

```bash
ip addr
```

To inspect the IPv4 configuration of a specific interface:

```bash
ip -4 addr show enp0s3
```

Observed network configuration:

| Parameter | Value |
|---|---|
| Network interface | enp0s3 |
| IPv4 address | 10.0.2.15 |
| CIDR prefix | /24 |
| Subnet mask | 255.255.255.0 |
| Broadcast address | 10.0.2.255 |

The `/24` prefix indicates that 24 bits identify the network and 8 bits identify the host portion.

### 5.4 Inspecting the routing table

```bash
ip route
```

Observed default route:

```text
default via 10.0.2.2 dev enp0s3
```

The address `10.0.2.2` is the default gateway used by the virtual machine in the VirtualBox NAT network.

The VirtualBox NAT mechanism allows the guest operating system to communicate with external networks.

### 5.5 Tracing network routes

The UDP-based traceroute test was performed using:

```bash
traceroute 8.8.8.8
```

The first visible hop was the VirtualBox gateway. Subsequent hops did not respond to the probes within the expected time.

An ICMP-based test was also performed:

```bash
sudo traceroute -I -m 10 8.8.8.8
```

The destination responded at the first visible hop:

```text
1 dns.google (8.8.8.8) 39.490 ms 39.877 ms 39.035 ms
```
![ICMP-based traceroute](screenshots/traceroute.png)

The results demonstrate that traceroute output can vary depending on the probe method and network behavior. Intermediate routers may filter or fail to respond to diagnostic packets.

---

## 6. Inspecting Network Ports and Connections

The `ss` utility provides information about network sockets, listening ports, and active connections.

### 6.1 Displaying listening TCP and UDP sockets

```bash
sudo ss -tuln
```

The command displays listening TCP and UDP sockets using numeric addresses and ports.

The SSH service was observed listening on:

```text
0.0.0.0:22
[::]:22
```

This indicates that SSH was listening on all IPv4 and IPv6 interfaces.

### 6.2 Inspecting active connections and processes

```bash
sudo ss -tunap
```
![Active connections and processes](screenshots/ss-tunap.png)

The command displays TCP and UDP sockets, including their states and associated processes.

Relevant observations included:

- DNS sockets on port 53 associated with `systemd-resolved`.
- A DHCP client socket using UDP port 68.
- SSH listening on TCP port 22.
- An established SSH connection.

### 6.3 Inspecting TCP connections

```bash
sudo ss -tnp
```
![Inspecting TCP and UDP connections](screenshots/tcp-udp-connections-ss-tun.png)

An established connection was observed:

```text
ESTAB 10.0.2.15:22 10.0.2.2:63151
```

The connection represented an active SSH session.

A second SSH session was opened from another Windows PowerShell window. The command then displayed two established TCP connections.

![Second SSH session](screenshots/tcp-connections-second-ssh.png)

This demonstrated that a single SSH service can handle multiple simultaneous connections using the same destination port.

**Key concepts:** TCP, UDP, listening sockets, established connections, ephemeral ports, and process-to-port association.

---

## 7. Log Analysis and Troubleshooting

System logs provide information about service activity, authentication events, and potential errors.

### 7.1 Inspecting SSH logs

```bash
sudo journalctl -u ssh --since today --no-pager
```
![SSH logs inspection](screenshots/ssh-logs.png)

The logs showed:

- SSH service startup events.
- Server listening on IPv4 and IPv6.
- Successful password authentication.
- Session creation through PAM.

An example of a successful authentication event:

```text
Accepted password for kate from 10.0.2.2 port 63151 ssh2
```

This message indicates that the user authenticated successfully through SSH.

### 7.2 Understanding PAM messages

The logs also included:

```text
pam_unix(sshd:session): session opened for user kate(uid=1000)
```

PAM (Pluggable Authentication Modules) is a framework used by Linux services to manage authentication and session-related operations.

### 7.3 Searching for authentication failures

```bash
sudo journalctl -u ssh --since today --no-pager | grep -Ei 'failed|invalid'
```

No matching lines were found in the retrieved logs.

This indicates that no messages containing those terms were present in the inspected records.

**Key concepts:** system logs, journalctl, authentication events, PAM, and troubleshooting.

---

## Conclusion

This lab provided practical experience with essential Linux server administration and networking tasks.

The exercises demonstrated how to manage services and processes, configure secure remote access, apply firewall rules, inspect network interfaces and routes, diagnose connectivity, monitor TCP and UDP sockets, and analyze system logs.

These skills are fundamental for Linux administration, IT support, infrastructure operations, and network troubleshooting.

---

## Tools and Technologies

- Ubuntu Server 24.04
- Oracle VirtualBox
- systemd / systemctl
- OpenSSH Server
- UFW
- iproute2 (`ip`, `ss`)
- ping
- traceroute
- ps, top, pgrep, kill
- journalctl
- grep
- Windows PowerShell
