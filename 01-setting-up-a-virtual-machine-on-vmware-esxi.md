Setting Up a Virtual Machine on VMware ESXi
1. Introduction
VMware ESXi is a Type-1 hypervisor (bare-metal hypervisor) that runs directly on physical server hardware. It allows users to create and manage multiple virtual machines (VMs) on a single physical server.

A Virtual Machine is a software-based computer that behaves like a physical computer. It has virtual CPU, RAM, storage, and network interfaces.
2. What is VMware ESXi?
VMware ESXi is a virtualization platform developed by VMware (now part of Broadcom).

It allows administrators to:
- Create virtual machines.
- Install different operating systems.
- Allocate CPU and RAM resources.
- Configure virtual networking.
- Manage virtual storage.
- Monitor virtual machine performance.
3. Requirements for Setting Up VMware ESXi
Before creating a virtual machine, ensure you have the following:
Hardware Requirements
- Physical server or compatible computer.
- Supported processor (CPU).
- Sufficient RAM.
- Storage (SSD or HDD).
- Network interface card (NIC).
Software Requirements
- VMware ESXi installed on the server.
- Access to VMware ESXi Host Client.
- Operating system ISO file (Windows or Linux).
- Web browser.
4. Understanding VMware ESXi Architecture
VMware ESXi consists of several important components:
1. Physical Hardware: CPU, RAM, storage, and network cards.
2. VMkernel: Core virtualization layer responsible for managing hardware resources.
3. Virtual Machines: Software-based computers running on ESXi.
4. Virtual Switch (vSwitch): Connects virtual machines to networks.
5. Datastore: Storage location where VM files are saved.
6. ESXi Host Client: Web-based interface used to manage ESXi.
5. Steps to Create a Virtual Machine on VMware ESXi
Step 1: Access VMware ESXi Host Client
1. Open a web browser.
2. Enter your ESXi server IP address.
3. Open the ESXi Host Client.
4. Enter your login credentials.
5. Click Login.
Step 2: Navigate to Virtual Machines
1. Open the ESXi Host Client dashboard.
2. Select Virtual Machines.
3. Click Create/Register VM.
Step 3: Select Creation Type
You will see different options:
- Create a new virtual machine.
- Deploy a virtual machine from an OVF or OVA file.
- Register an existing virtual machine.
Select Create a new virtual machine.
Step 4: Name the Virtual Machine
Enter the following details:
- Virtual Machine Name: Ubuntu-Server
- Compatibility: Select the appropriate ESXi compatibility version.
- Guest OS Family: Linux.
- Guest OS Version: Ubuntu Linux (64-bit).
Click Next.
Step 5: Select Storage
Choose the datastore where the virtual machine files will be stored.

A datastore contains:
- Virtual machine configuration files.
- Virtual hard disks.
- ISO files.
- Snapshot files.
Select an available datastore and click Next.
Step 6: Customize Virtual Machine Hardware
Configure the virtual hardware.
Component	Example Configuration
CPU	2 vCPUs
RAM	4 GB
Hard Disk	40 GB
Network Adapter	VM Network
CD/DVD Drive	Ubuntu ISO
Firmware	BIOS or UEFI
These are example values. Actual requirements depend on the operating system and workload.
Step 7: Attach ISO File
1. Locate the CD/DVD Drive settings.
2. Select Datastore ISO File.
3. Browse the datastore.
4. Select your operating system ISO file.
5. Enable Connect at Power On.
The ISO file contains the operating system installation files.
Step 8: Review Configuration
Check all virtual machine settings:
- VM Name.
- CPU allocation.
- RAM allocation.
- Storage capacity.
- Network configuration.
- Operating system ISO.
Click Finish.
Step 9: Power On the Virtual Machine
1. Select your newly created virtual machine.
2. Click Power On.
3. Open the VM Console.
4. Wait for the operating system installer to start.
Step 10: Install the Operating System
Follow the operating system installation instructions.

For Ubuntu:
1. Select the language.
2. Configure keyboard settings.
3. Select installation type.
4. Configure storage.
5. Create a user account.
6. Complete installation.
7. Restart the virtual machine.
Your virtual machine is now ready to use.
6. Virtual Machine Networking
Networking allows virtual machines to communicate with other systems.

VMware ESXi supports different networking configurations.
1. Bridged Networking
The VM connects to the external network through the ESXi virtual switch and physical network adapter.
2. NAT Networking
Network Address Translation allows virtual machines to access external networks through an address translation mechanism.
3. Host-Only / Isolated Networking
A virtual machine communicates within an isolated virtual network, depending on the network configuration.

Note: ESXi networking is configured using virtual switches, port groups, and physical NICs. NAT is not a standard built-in port group type.
7. Important VMware ESXi Components
Component	Description
ESXi Host	Physical server running ESXi
Hypervisor	Creates and manages virtual machines
Datastore	Stores VM files
vSwitch	Connects virtual machines to networks
VMkernel	Manages virtualization and hardware resources
VM Console	Provides access to the VM screen
Snapshot	Captures a VM's state at a particular point
8. Advantages of Virtual Machines
1. Cost Reduction: Multiple virtual machines can run on one physical server.
2. Resource Management: CPU, RAM, and storage can be allocated as required.
3. Isolation: Virtual machines operate independently.
4. Flexibility: Different operating systems can run on the same server.
5. Testing: Useful for testing applications and operating systems.
6. Scalability: Virtual machines can be created and configured as needed.
7. Disaster Recovery: VM backups and replication can help with recovery.
9. Common Problems and Solutions
Problem	Possible Solution
VM does not power on	Check available CPU, RAM, and storage
ISO file not detected	Verify ISO location and CD/DVD settings
No network connectivity	Check virtual switch and port group
Operating system installation fails	Verify ISO integrity and compatibility
Insufficient storage	Free up datastore space
VM performance is slow	Review resource allocation
10. VMware ESXi vs VMware Workstation
Feature	VMware ESXi	VMware Workstation
Type	Type-1 Hypervisor	Type-2 Hypervisor
Runs on	Physical server hardware	Host operating system
Usage	Enterprise virtualization	Desktop virtualization
Management	ESXi Host Client / vCenter	Desktop application
Performance	Direct hardware access	Runs through host OS
11. Conclusion
VMware ESXi is a powerful virtualization platform that allows administrators to create and manage multiple virtual machines on a single physical server.

Setting up a virtual machine involves selecting the VM configuration, allocating hardware resources, choosing storage, attaching an operating system ISO, and installing the operating system.

Virtualization is widely used in data centers, cloud computing, server management, software testing, and IT infrastructure.
Suggested GitHub folder structure:
Virtualization/
│
├── 01-setting-up-a-virtual-machine-on-vmware-esxi.md
├── 02-vmware-esxi-architecture.md
├── 03-virtual-machine-networking.md
└── 04-virtual-machine-management.md
