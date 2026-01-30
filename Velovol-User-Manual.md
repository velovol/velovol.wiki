# Velovol User Manual

Complete guide for Server Setup, Client Usage, and Admin Workflows.

```
default user: root
default password: password
```

## 1. Server Setup

### 1.1 System Requirements
*   **Operating System:** Linux / Windows Server / macOS Server
*   **Network:** LAN or accessible secure network
*   **Storage:** User-provided (ZFS or Local Disk)
*   **Ports:** Configurable TCP port for client connections

### 1.2 Installation & Configuration
Download the `velovol-adm` executable and place it in your server directory (e.g., `/opt/velovol/`).

**Grant Execution Permissions:**
```bash
chmod +x /opt/velovol/velovol-adm
```

**Configuration (config.yaml):**

Create a config.yaml file in the same directory:
```yaml
server:
  port: 8080

log:
  level: info  # Options: info, debug, error

ansible:
  private_key: "~/.ssh/id_ed25519"
  port: 22
  become_user: "root"
  become_method: "sudo"

monitor:
  interval: 60  # Monitoring interval in seconds
```

### 1.3 SSH Key Generation

Generate an Ed25519 key pair for secure communication:
```Bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C "velovol" -N ""
```
* Deploy the **Public Key** to your storage system.
* Ensure the **Private Key** path matches your `config.yaml`.

### 1.4 Start Service
```Bash
./velovol-adm
```
Once started, the server is ready to accept client connections.

## 2. Client Usage
### 2.1 System Requirements
* **OS Support:** Windows 10/11, macOS (Silicon/Intel), Modern Linux Distros
* **Storage:** Zero local storage required.
### 2.2 Download & Installation
1. Download the Velovol Client for your OS.
1. Run the installer and follow the on-screen instructions.
1. Launch the application.
### 2.3 Administrator Operations
1. **Create Environment:** Configure code repositories and IDE settings in a "Master" environment.
1. **Snapshot & Distribute:** Unmount the virtual disk and create a snapshot. Assign this snapshot to user groups.
1. **Updates:** Modify the master, snapshot again, and users will see the update available.
### 2.4 Developer Operations
1. **Launch Client:** Open the Velovol Client application.
1. **Mount Environment:** Double-click the assigned snapshot. It will mount as a local drive (e.g., V:\).
1. **Start Coding:** Open your project in the virtual drive.
### 2.5 Update & Synchronization

When an administrator publishes a new template version:

* Developers simply remount the drive.
* The latest environment state (tools, code, configs) is instantly available.
* The client automatically identifies the latest version; no manual patching is needed.

## 3. Administrator Quick Start
Follow these steps to set up Velovol and prepare environments for users.

### 3.1 Create a Portal
A Portal is a node that hosts Velovol disks. It must be deployed on the same machine as the ZFS storage.

**How to create a portal:**

1. Open Velovol Client and log in as an Administrator.

1. Click Create Portal.

1. Enter the IP address and SSH credentials of the ZFS node.

1. Click Deploy.

### 3.2 Connect Storage & Create Project

**Connect ZFS Storage**

Velovol uses ZFS to store and distribute environments.


**Create a Project**

A Project groups users, environments, and instances.



### 3.3 Users & Instance Registration
**Create Users**

* Username：Must match OS login name


**Instance Auto-Registration**

An Instance represents a client machine. No manual setup is required.


### 3.4 Prepare & Distribute Environments
* Create a Velovol disk.
* Mount the disk locally.
* Configure tools and dependencies.
* Unmount the disk.
* Create a snapshot.
* Clone snapshot disk to users.
* Success: Users can start development immediately after mounting the assigned disk.


