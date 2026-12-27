# Configuring SSH on Ubuntu Virtual Machine

## 1. Introduction

SSH stands for **Secure Shell**. It is a network protocol used to securely connect to and manage a remote computer over a network.

SSH allows users to access an Ubuntu Virtual Machine (VM) from another computer without physically using the VM's terminal.

SSH provides:
- Secure remote login.
- Encrypted communication.
- Remote command execution.
- Secure file transfer.
- Remote server administration.

SSH commonly uses **TCP port 22**.

## 2. What Is OpenSSH?

OpenSSH is an open-source implementation of the SSH protocol.

It provides tools for:
- Connecting to remote systems.
- Managing remote servers.
- Transferring files securely.
- Authenticating users.

The two main components are:

| Component | Description |
|---|---|
| SSH Client | Used to connect to another computer. |
| SSH Server | Accepts incoming SSH connections. |

## 3. Requirements

Before configuring SSH, make sure you have:

1. An Ubuntu Virtual Machine.
2. A working network connection.
3. Terminal access to Ubuntu.
4. Another computer or VM to act as the SSH client.

## 4. Update Ubuntu Packages

First, update the Ubuntu package repository.

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade -y
```

## 5. Install OpenSSH Server

Install the OpenSSH server package.

```bash
sudo apt install openssh-server -y
```

This installs the SSH server software required to accept remote connections.

## 6. Start the SSH Service

Start the SSH service:

```bash
sudo systemctl start ssh
```

Enable SSH to start automatically when Ubuntu boots:

```bash
sudo systemctl enable ssh
```

## 7. Check SSH Service Status

To verify whether SSH is running, execute:

```bash
sudo systemctl status ssh
```

If SSH is working correctly, you should see:

```text
Active: active (running)
```

This indicates that the SSH service is running.

## 8. Find the Ubuntu VM IP Address

To connect to the Ubuntu VM, you need its IP address.

Run:

```bash
ip addr
```

Or:

```bash
hostname -I
```

Example output:

```text
192.168.1.100
```

This is an example IP address. Your VM will have its own address.

## 9. Configure the Firewall

Ubuntu uses UFW (Uncomplicated Firewall) to manage firewall rules.

Check firewall status:

```bash
sudo ufw status
```

If UFW is active, allow SSH connections:

```bash
sudo ufw allow OpenSSH
```

Verify the firewall rules:

```bash
sudo ufw status
```

**Important:** Configure firewall access according to your VM's network environment.

## 10. Connect to Ubuntu VM Using SSH

From another computer that has an SSH client installed, execute:

```bash
ssh username@192.168.1.100
```

Replace:
- `username` with your Ubuntu username.
- `192.168.1.100` with your VM's actual IP address.

Example:

```bash
ssh ubuntu@192.168.1.100
```

Accept the host authenticity prompt when connecting to a trusted VM for the first time, then enter your password if prompted.

After successful authentication, you will access the Ubuntu VM remotely.

## 11. SSH Configuration File

The SSH server configuration file is:

```text
/etc/ssh/sshd_config
```

This file controls SSH server settings.

To open it:

```bash
sudo nano /etc/ssh/sshd_config
```

Some important configuration options include:

| Setting | Purpose |
|---|---|
| Port | Specifies the SSH listening port. |
| PermitRootLogin | Controls root account login. |
| PasswordAuthentication | Controls password-based authentication. |
| PubkeyAuthentication | Controls public-key authentication. |
| AllowUsers | Specifies users allowed to connect. |

Always check the configuration before applying changes.

## 12. Restart SSH Service

After modifying SSH configuration, validate it:

```bash
sudo sshd -t
```

If no errors are reported, restart the SSH service:

```bash
sudo systemctl restart ssh
```

Check its status again:

```bash
sudo systemctl status ssh
```

Keep your existing VM console session available while testing SSH changes to avoid losing access.

## 13. SSH Authentication Methods

SSH supports different authentication methods.

### A. Password Authentication

The user enters their Ubuntu account password to authenticate.

### B. Public-Key Authentication

Public-key authentication uses two cryptographic keys:

- Public Key: Stored on the remote server.
- Private Key: Kept securely on the client computer.

The private key should never be shared.

Generate an Ed25519 SSH key pair on the client:

```bash
ssh-keygen -t ed25519
```

Copy the public key to your Ubuntu VM:

```bash
ssh-copy-id username@192.168.1.100
```

You can then authenticate using your SSH key.

## 14. Common SSH Commands

| Command | Purpose |
|---|---|
| `ssh username@IP` | Connect to a remote machine. |
| `sudo systemctl start ssh` | Start SSH service. |
| `sudo systemctl stop ssh` | Stop SSH service. |
| `sudo systemctl restart ssh` | Restart SSH service. |
| `sudo systemctl status ssh` | Check SSH status. |
| `sudo systemctl enable ssh` | Enable SSH at startup. |
| `hostname -I` | Display IP address. |
| `sudo ufw status` | Check firewall status. |
| `sudo sshd -t` | Validate SSH configuration. |

## 15. Troubleshooting SSH Problems

### Problem 1: Connection Refused

Possible reasons:
- SSH service is not running.
- OpenSSH server is not installed.
- SSH port is not accessible.

Solution:

```bash
sudo systemctl start ssh
```

### Problem 2: Connection Timed Out

Possible reasons:
- Network connectivity problems.
- Incorrect IP address.
- Firewall restrictions.
- VM network configuration issues.

### Problem 3: Permission Denied

Possible reasons:
- Incorrect username.
- Incorrect password.
- SSH key authentication problems.

Check the username and authentication configuration.

### Problem 4: SSH Service Failed

Check SSH configuration:

```bash
sudo sshd -t
```

View SSH service logs:

```bash
sudo journalctl -u ssh
```

## 16. Benefits of SSH

1. Provides encrypted communication.
2. Supports secure remote administration.
3. Allows remote command execution.
4. Supports secure file transfers.
5. Supports public-key authentication.
6. Helps administrators manage remote Linux servers.

## 17. Conclusion

Configuring SSH on an Ubuntu Virtual Machine allows users to access and manage the system remotely.

By installing OpenSSH Server, starting the SSH service, checking the IP address, configuring firewall access, and connecting through an SSH client, we can establish a secure remote connection.

SSH is an important technology in Linux administration, networking, cloud computing, and server management.

---

## 18. Important Practical Commands

```bash
# Update Ubuntu
sudo apt update

# Install SSH server
sudo apt install openssh-server -y

# Start SSH
sudo systemctl start ssh

# Enable SSH at startup
sudo systemctl enable ssh

# Check SSH status
sudo systemctl status ssh

# Find IP address
hostname -I

# Allow SSH through UFW
sudo ufw allow OpenSSH

# Validate SSH configuration
sudo sshd -t

# Connect remotely
ssh username@IP_ADDRESS
```virtualization/Screenshot 2026-12-27 221804.png
