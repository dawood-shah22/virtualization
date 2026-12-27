# Network Configuration and Troubleshooting in Virtual Machines

## 1. Introduction

Network configuration in a Virtual Machine (VM) involves setting up network connections so that the virtual machine can communicate with other computers, servers, and the internet.

Network troubleshooting is the process of identifying and fixing network-related problems that prevent a VM from communicating properly.

These concepts are important in:
- Virtualization
- System administration
- Cloud computing
- Networking
- Linux administration

## 2. What Is Network Configuration?

Network configuration is the process of setting up network parameters on a computer or virtual machine.

It includes:
- IP address configuration
- Subnet mask configuration
- Default gateway configuration
- DNS server configuration
- Network adapter configuration

### Important Network Components

| Component | Description |
|---|---|
| IP Address | Identifies a device on a network. |
| Subnet Mask | Defines the network and host portions of an IPv4 address. |
| Default Gateway | Connects a local network to other networks. |
| DNS Server | Converts domain names into IP addresses. |
| MAC Address | Identifies a network interface at the data-link layer. |
| DHCP | Automatically assigns IP configuration to devices. |

## 3. Network Modes in Virtual Machines

Virtualization platforms such as VMware and VirtualBox provide different network modes.

### A. NAT (Network Address Translation)

NAT allows a VM to access external networks using the host computer's network connection.

Features:
- VM can access the internet.
- VM uses a private IP address.
- External devices generally cannot directly initiate connections to the VM without additional configuration.

Example:

```text
Internet
   |
Host Computer
   |
NAT Network
   |
Ubuntu Virtual Machine
```

### B. Bridged Networking

Bridged networking connects the VM to the same physical network as the host.

Features:
- VM receives an IP address from the network's DHCP server, if available.
- VM behaves like another device on the network.
- Other devices on the network can potentially communicate with the VM.

Example:

```text
          Router
             |
     ----------------
     |              |
 Host Computer   Virtual Machine
```

### C. Host-Only Networking

Host-only networking creates a private network between the host computer and its virtual machines.

Features:
- Host can communicate with the VM.
- VMs on the same host-only network can communicate.
- Internet access is generally unavailable unless additional routing is configured.

Example:

```text
       Host Computer
             |
       Host-Only Network
          /       \
        VM1       VM2
```

### D. Internal Networking

Internal networking allows virtual machines connected to the same internal network to communicate with each other.

Features:
- Communication between VMs.
- Isolated from the host's normal network.
- Useful for isolated networking labs.

## 4. Checking Network Configuration in Ubuntu

Ubuntu provides several commands to inspect network configuration.

### Check IP Address

```bash
ip addr
```

This displays network interfaces and their IP addresses.

### Check Network Interfaces

```bash
ip link
```

This displays available network interfaces and their states.

### Check Routing Table

```bash
ip route
```

This displays routing information, including the default gateway.

### Check DNS Configuration

```bash
resolvectl status
```

This displays DNS configuration and DNS servers.

## 5. Configuring IP Address in Ubuntu

Ubuntu uses Netplan for network configuration on many installations.

### Step 1: Find Netplan Configuration

```bash
ls /etc/netplan/
```

### Step 2: Open Configuration File

```bash
sudo nano /etc/netplan/01-netcfg.yaml
```

The filename may differ depending on the Ubuntu installation.

### Step 3: Configure DHCP

Example configuration:

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: true
```

Here:
- `network` defines network configuration.
- `version: 2` specifies the Netplan configuration version.
- `ens33` is an example network interface.
- `dhcp4: true` enables IPv4 DHCP.

Use your actual interface name.

### Step 4: Apply Configuration

```bash
sudo netplan apply
```

### Step 5: Verify IP Address

```bash
ip addr
```

## 6. Understanding DHCP

DHCP stands for Dynamic Host Configuration Protocol.

It automatically provides network configuration to devices.

DHCP typically assigns:
- IP address
- Subnet mask
- Default gateway
- DNS server

### DHCP Process

DHCP uses four main steps:

1. Discover – Client searches for a DHCP server.
2. Offer – Server offers an IP address.
3. Request – Client requests the offered address.
4. Acknowledgment – Server confirms the assignment.

This process is called DORA.

## 7. Testing Network Connectivity

Network connectivity testing helps identify communication problems.

### A. Ping Command

The ping command checks whether another device is reachable.

```bash
ping 8.8.8.8
```

To stop the command, press `Ctrl + C`.

### B. Test Localhost

```bash
ping 127.0.0.1
```

This checks the local TCP/IP networking stack.

### C. Test Default Gateway

First, identify your gateway:

```bash
ip route
```

Then ping its IP address:

```bash
ping GATEWAY_IP
```

### D. Test DNS Resolution

```bash
nslookup google.com
```

Alternatively:

```bash
dig google.com
```

These commands help check whether DNS resolution is working.

## 8. Network Troubleshooting in Virtual Machines

Network troubleshooting means identifying and resolving network problems.

### Problem 1: VM Has No Internet Connection

Possible causes:
- Incorrect VM network mode.
- Network adapter is disconnected.
- DHCP is not working.
- Host internet connection is unavailable.

Solutions:
1. Check the VM network adapter settings.
2. Verify the selected network mode.
3. Check the IP address.
4. Test the default gateway.
5. Check DNS configuration.

Useful commands:

```bash
ip addr
ip route
ping 8.8.8.8
```

### Problem 2: VM Is Not Getting an IP Address

Possible causes:
- DHCP server is unavailable.
- Virtual network adapter is disconnected.
- Network configuration is incorrect.

Check:

```bash
ip addr
```

Check the network service:

```bash
sudo systemctl status NetworkManager
```

Note: NetworkManager may not be used on every Ubuntu installation.

### Problem 3: DNS Is Not Working

DNS problems occur when a computer cannot translate domain names into IP addresses.

Test connectivity using:

```bash
ping 8.8.8.8
```

Test DNS using:

```bash
nslookup google.com
```

If IP connectivity works but domain resolution fails, investigate DNS settings.

### Problem 4: VM Cannot Communicate With Host

Possible causes:
- Incorrect network mode.
- Different network subnets.
- Firewall restrictions.
- Incorrect IP configuration.

Solutions:
- Check the VM network adapter.
- Verify IP addresses.
- Check subnet configuration.
- Inspect firewall rules.

### Problem 5: Network Interface Is Down

Check interface status:

```bash
ip link
```

Bring an interface up:

```bash
sudo ip link set ens33 up
```

Replace `ens33` with your actual interface name.

## 9. Important Linux Networking Commands

| Command | Purpose |
|---|---|
| `ip addr` | Displays IP addresses. |
| `ip link` | Displays network interfaces. |
| `ip route` | Displays routing table. |
| `ping` | Tests network connectivity. |
| `hostname -I` | Displays assigned IP addresses. |
| `nslookup` | Checks DNS resolution. |
| `dig` | Performs DNS queries. |
| `traceroute` | Shows the network path to a destination. |
| `ss -tuln` | Displays listening network sockets. |
| `resolvectl status` | Displays DNS configuration. |
| `sudo netplan apply` | Applies Netplan configuration. |

## 10. Difference Between NAT, Bridged, and Host-Only

| Feature | NAT | Bridged | Host-Only |
|---|---|---|---|
| Internet Access | Usually yes | Usually yes | Usually no |
| Host Communication | Yes | Yes | Yes |
| VM-to-VM Communication | Depends on NAT network configuration | Usually yes | Yes |
| External Network Access | Through NAT | Direct network connection | No, by default |
| Main Purpose | Internet access | LAN connectivity | Private lab network |

## 11. Practical Lab: Configure and Test VM Networking

### Objective

To configure network connectivity on an Ubuntu Virtual Machine and troubleshoot common network problems.

### Requirements

- VMware or VirtualBox.
- Ubuntu Virtual Machine.
- Working host network connection.

### Procedure

**Step 1: Open VM Network Settings**

Open your virtualization software and check the VM network adapter.

Select NAT mode for basic internet connectivity.

**Step 2: Start Ubuntu VM**

Boot the Ubuntu virtual machine.

**Step 3: Check IP Address**

```bash
ip addr
```

**Step 4: Check Default Gateway**

```bash
ip route
```

**Step 5: Test Connectivity**

```bash
ping 8.8.8.8
```

**Step 6: Test DNS**

```bash
nslookup google.com
```

**Step 7: Verify Internet Access**

```bash
curl -I https://example.com
```

If the commands work successfully, the VM has basic network connectivity.

### Expected Result

The Ubuntu VM should:
- Receive a valid IP address.
- Have a default gateway.
- Communicate with reachable network destinations.
- Resolve domain names through DNS.
- Access the internet when the selected network mode supports it.

## 12. Best Practices for VM Networking

1. Use NAT for basic internet connectivity.
2. Use bridged networking when LAN connectivity is required.
3. Use host-only networking for isolated testing.
4. Keep network configuration files backed up.
5. Use strong firewall rules.
6. Verify IP addresses and gateways regularly.
7. Avoid unnecessary exposure of VM services.
8. Document network configurations.

## 13. Conclusion

Network configuration and troubleshooting are essential skills in virtualization and system administration.

Understanding IP addresses, subnet masks, gateways, DNS, DHCP, and virtual network modes helps administrators manage virtual machines effectively.

Linux networking commands such as `ip addr`, `ip route`, `ping`, and `nslookup` make it easier to identify and resolve network problems.

