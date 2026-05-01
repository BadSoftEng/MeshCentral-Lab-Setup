# MeshCentral Lab Setup

A self-hosted **MeshCentral** server and agent setup for remote device management and monitoring, including network and firewall configuration. This lab demonstrates real-world system administration skills using a centralized server with distributed agents architecture where the server machine runs MeshCentral and manages remote client machines via a web browser interface.

---

## Table of Contents

- [Overview](#overview)
- [Lab Architecture](#lab-architecture)
- [Prerequisites](#prerequisites)
- [MeshCentral Server – Master Machine](#meshcentral-server--master-machine)
  - [Installation](#installation)
  - [Setup](#setup)
  - [Firewall Configuration](#firewall-configuration)
  - [Creating Groups](#creating-groups)
  - [Setup Agent Based on OS and Architecture](#setup-agent-based-on-os-and-architecture)
  - [Run MeshCentral Server Via Browser](#run-meshcentral-server-via-browser)
- [MeshCentral Agent – Slave Machine](#meshcentral-agent--slave-machine)
  - [Installation](#installation-1)
  - [Setup Agent](#setup-agent)
  - [Firewall Configuration](#firewall-configuration-1)
  - [Run Agent](#run-agent)
- [Tools Used](#tools-used)

---

## Overview

MeshCentral is a free, open-source remote management solution that allows you to monitor and control machines remotely through a web browser. This project documents the full setup of a MeshCentral environment including:

- A **server (master machine)** that hosts the MeshCentral web platform
- A **client (slave machine)** that runs the MeshCentral agent and connects back to the server
- Firewall configuration on both ends using **PowerShell** and **CMD (netsh)**
- Remote desktop, file transfer, and device monitoring through the browser

---

## Lab Architecture

```
┌─────────────────────────┐          ┌─────────────────────────┐
│   Master Machine        │          │   Slave Machine         │
│   (MeshCentral Server)  │◄────────►│   (MeshCentral Agent)   │
│                         │  Port    │                         │
│  - Node.js              │  80/443  │  - MeshCentral Agent    │
│  - MeshCentral Server   │          │  - Connects to Server   │
│  - Web Dashboard        │          │  - Managed Remotely     │
└─────────────────────────┘          └─────────────────────────┘
         │
         │ Browser Access
         ▼
   https://[server-ip]:443
```

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| OS | Windows 10/11 or Windows Server |
| Node.js | Required on the server machine |
| Network | Both machines on same network or reachable over internet |
| Permissions | Administrator/sudo rights on both machines |
| Ports | 80 (HTTP) and 443 (HTTPS) open on firewall |

---

## MeshCentral Server – Master Machine

### Installation

Step-by-step guide to installing MeshCentral on the server machine:

1. **Install Node.js** – Download and install Node.js from [nodejs.org](https://nodejs.org). MeshCentral requires Node.js to run.

2. **Install MeshCentral via npm** – Open PowerShell as Administrator and run:

```powershell
npm install -g meshcentral
```

3. **Verify installation** – Confirm MeshCentral installed successfully:

```powershell
meshcentral --version
```

4. **Run MeshCentral for the first time** to generate default config files:

```powershell
node node_modules/meshcentral
```

---

### Setup

Initial configuration after installation:

1. **Locate the config file** – After the first run, MeshCentral generates a `config.json` file in:

```
C:\Users\<YourUser>\AppData\Local\MeshCentral\meshcentral-data\config.json
```

2. **Edit `config.json`** – Set the server name, domain, and ports:

```json
{
  "settings": {
    "Cert": "your-server-ip-or-hostname",
    "Port": 443,
    "AliasPort": 443
  },
  "domains": {
    "": {
      "Title": "MeshCentral Lab",
      "Title2": "Remote Management"
    }
  }
}
```

3. **Create the admin account** – On first browser access, MeshCentral will prompt you to create an admin username and password.

4. **Access the dashboard** – Navigate to:

```
https://localhost:443
```

> <b>!</b> You may see a browser certificate warning since MeshCentral uses a self-signed certificate by default. Accept and proceed.

---

### Firewall Configuration

Configuring the firewall on the server machine using **PowerShell** to create new inbound firewall rules and allow HTTP/HTTPS traffic on ports **80** and **443**, ensuring incoming connections from agents and browsers are permitted.

PowerShell cmdlets like `New-NetFirewallRule` are used to define the rules precisely, specifying the port, protocol (TCP), and direction (inbound), while keeping unnecessary ports closed to minimize the attack surface.

**Open PowerShell as Administrator and run:**

```powershell
# Allow inbound HTTP traffic on port 80
New-NetFirewallRule -DisplayName "MeshCentral HTTP" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 80 `
  -Action Allow `
  -Profile Any

# Allow inbound HTTPS traffic on port 443
New-NetFirewallRule -DisplayName "MeshCentral HTTPS" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 443 `
  -Action Allow `
  -Profile Any
```

**Verify the rules were created:**

```powershell
Get-NetFirewallRule -DisplayName "MeshCentral*"
```

---

### Creating Groups

Organizing devices into groups (called **meshes**) inside the MeshCentral dashboard:

1. **Log in** to the MeshCentral dashboard at `https://[server-ip]:443`
2. Click **"My Devices"** in the left sidebar
3. Click **"Add Device Group"**
4. Choose the mesh type:
   - **Managed using installed agent** – for agent-based remote control (used in this lab)
   - **Managed using Intel AMT** – for hardware-level management
5. **Name your group** based on OS type or purpose (e.g., `Windows-Lab`, `Linux-Servers`)
6. Set **access permissions** per group if needed (admin vs read-only)
7. Click **Create** – the group will now appear in your dashboard ready to receive agents

> Organizing devices into groups makes it easier to apply policies, run batch commands, and monitor multiple machines.

---

### Setup Agent Based on OS and Architecture

Generating the correct agent installer from the MeshCentral dashboard:

1. In the dashboard, click your **device group**
2. Click **"Add Agent"** or the **"+"** button
3. Select the **target OS**:
   - Windows
   - Linux
   - macOS
4. Select the **architecture**:
   - x86 (32-bit)
   - x64 (64-bit)
   - ARM / ARM64
5. **Download the installer** – MeshCentral generates a custom agent pre-configured with your server address and group key
6. **Transfer the installer** to the slave machine via USB, shared folder, or file transfer

>  Each agent installer is unique to your server — it already contains your server's address and group fingerprint, so no manual configuration is needed on the client side.

---

### Run MeshCentral Server Via Browser

Accessing and managing all connected devices through the MeshCentral web interface:

1. Open your browser and navigate to:

```
https://[server-ip]:443
```

2. **Log in** with your admin credentials
3. From the dashboard you can:
   -  **View connected devices** and their online/offline status
   -  **Launch remote desktop sessions** directly in the browser
   -  **Run remote terminal/PowerShell commands**
   -  **Transfer files** between server and client
   -  **Monitor hardware info** (CPU, RAM, disk usage)
   -  **Set alerts** for device disconnects or events

---

##  MeshCentral Agent – Slave Machine

### Installation

Installing the MeshCentral agent on the client machine:

1. **Copy the agent installer** generated from the server to the slave machine
2. **Run the installer as Administrator** (right-click → Run as Administrator on Windows)
3. Follow the installation wizard
4. The agent installs as a **Windows Service** that runs automatically in the background:

```powershell
# Verify the agent service is running
Get-Service -Name "Mesh Agent"
```

Expected output: `Status: Running`

---

### Setup Agent

Connecting the agent to the MeshCentral server:

1. Since the agent installer was generated directly from the server dashboard, it already contains:
   - The **server address and port**
   - The **mesh group key**
   - The **server certificate fingerprint** (prevents man-in-the-middle attacks)

2. After installation, the agent connects automatically. Verify it appears in the server dashboard under your device group.

3. **Check the agent connection status locally:**

```powershell
# Check if agent service is running
Get-Service -Name "Mesh Agent"

# View agent logs (Event Viewer)
Get-EventLog -LogName Application -Source "Mesh Agent" -Newest 10
```

>  If the device appears in the MeshCentral dashboard with a green indicator, the connection is successful.

---

### Firewall Configuration

Configuring the client machine's firewall to allow the agent to make outbound connections to the MeshCentral server. This lab demonstrates two different approaches to achieve the same result, showcasing knowledge of both modern and legacy Windows tools.

---

#### Method 1 — PowerShell (`New-NetFirewallRule`)

Used to create a new firewall profile and allow outbound traffic on ports **80** and **443**:

```powershell
# Allow outbound HTTP traffic on port 80
New-NetFirewallRule -DisplayName "MeshCentral Agent HTTP" `
  -Direction Outbound `
  -Protocol TCP `
  -LocalPort 80 `
  -Action Allow `
  -Profile Any

# Allow outbound HTTPS traffic on port 443
New-NetFirewallRule -DisplayName "MeshCentral Agent HTTPS" `
  -Direction Outbound `
  -Protocol TCP `
  -LocalPort 443 `
  -Action Allow `
  -Profile Any
```

---

#### Method 2 — CMD with `netsh`

Used as an alternative method via Command Prompt to allow the same outbound traffic. This approach is valuable in environments where PowerShell is restricted or unavailable:

```cmd
:: Allow outbound HTTP traffic on port 80
netsh advfirewall firewall add rule name="MeshCentral Agent HTTP" ^
  dir=out ^
  action=allow ^
  protocol=TCP ^
  localport=80

:: Allow outbound HTTPS traffic on port 443
netsh advfirewall firewall add rule name="MeshCentral Agent HTTPS" ^
  dir=out ^
  action=allow ^
  protocol=TCP ^
  localport=443
```

---

>  **Why both methods?** Knowing `New-NetFirewallRule` (PowerShell) and `netsh advfirewall` (CMD) is a valuable sysadmin skill. Some enterprise environments restrict PowerShell execution policies, making `netsh` the only available option. Both produce the same firewall rule — the difference is the tool used to create it.

---

### Run Agent

Starting and verifying the agent on the client machine:

1. **The agent service starts automatically** after installation. To manually start/stop it:

```powershell
# Start the agent
Start-Service -Name "Mesh Agent"

# Stop the agent
Stop-Service -Name "Mesh Agent"

# Restart the agent
Restart-Service -Name "Mesh Agent"
```

2. **Verify connectivity from the server side** – Check the MeshCentral dashboard for the device to appear online with a green dot.

3. **Test remote features from the server browser:**
   - ✅ Remote Desktop – visual desktop control
   - ✅ Remote Terminal – run commands remotely
   - ✅ File Manager – browse and transfer files
   - ✅ Device Info – view hardware and OS details

---

##  Tools Used

| Tool | Purpose |
|------|---------|
| MeshCentral | Remote device management platform |
| Node.js | Runtime for MeshCentral server |
| PowerShell | Firewall rule creation on both machines |
| CMD + netsh | Alternative firewall configuration on agent machine |
| Windows Firewall | Network access control |
| Web Browser | MeshCentral dashboard access |
