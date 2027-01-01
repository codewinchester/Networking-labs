# Phase 4: Network Security

## 1. Background Story
With inter-VLAN routing in place, all departments can reach each other. The attorneys' machines hold sensitive legal documents, and reception and paralegal staff should not be able to reach them. The printer, however, is shared and must stay reachable by everyone.

## 2. Requirements
* **Creating an ACL:** First, I used an access control list to restrict communication from VLAN 20 to VLAN 10 while preserving access to the printer and other legitimate traffic.
* **Remote Router Access:** Then, I configured SSH to replace Telnet and secure remote device administration.
* **Port Security:** Next, I used Switch Port Security to ensure each access port only allows one device to connect.
* **Network hardening:** Finally, I applied basic device hardening by protecting administrative passwords, adding a login warning banner and shutting down unused switch ports.

## 3. Network Topology
![Phase 1 Topology](./Topology.png)

### 4. Applying the ACL on R2

**Configuration**
```cisco
interface gig0/0/0.20
 ip access-group DENY_VLAN20_TO_VLAN10 in
```

**Command breakdown:**
- `interface gig0/0/0.20` — Selects the router subinterface connected to VLAN 20.
- `ip access-group ... in` — Applies the ACL to traffic entering the router from VLAN 20, allowing unwanted traffic to be blocked before it gets routed elsewhere.

### 5. Configuring SSH on R2

**Configuration**
```cisco
ip domain-name lawfirm.local
crypto key generate rsa
ip ssh version 2
username admin secret <password>
line vty 0 4
 transport input ssh
 login local
```

**Command breakdown:**
- `ip domain-name` — Sets a domain name that IOS requires before generating RSA keys for SSH.
- `crypto key generate rsa` — Generates the cryptographic keys used by SSH to secure remote communication (we used 1024 bits).
- `ip ssh version 2` — Enables SSH version 2, which provides more secure remote access than Telnet.
- `username admin secret` — Creates a local administrator account with a protected password.
- `line vty 0 4` — Selects the virtual terminal lines used for remote device access.
- `transport input ssh` — Allows SSH connections while preventing Telnet access.
- `login local` — Tells the router to authenticate remote users using its locally configured usernames and passwords.

### 6. Setting the Enable Secret on R2

**Configuration**
```cisco
enable secret <password>
```

**Command breakdown:**
- `enable secret` — Sets a protected password required to move from user EXEC mode (`R2>`) to privileged EXEC mode (`R2#`), where administrative commands and configuration changes are available.

### 7. Configuring Port Security on SW1

**Configuration**
```cisco
interface range fa0/1 - 5
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
```

**Command breakdown:**
- `interface range` — Selects multiple switch ports so the same configuration can be applied to all of them.
- `switchport port-security` — Enables port security on the selected access ports.
- `maximum 1` — Allows only one secure MAC address per port.
- `mac-address sticky` — Automatically learns the connected device's MAC address and adds it to the secure MAC address table.
- `violation restrict` — Drops traffic from unauthorised MAC addresses while keeping the port active and recording security violations.

*Note: We excluded the trunk port (Gig0/1) because it needs to carry traffic from multiple devices across different VLANs.*

### 8   . Basic Device Hardening

**Configuration**
```cisco
service password-encryption
banner motd #Unauthorized access is prohibited. Authorized personnel only.#

interface range fa0/6 - 24
 shutdown

interface gig0/2
 shutdown
```

**Command breakdown:**
- `service password-encryption` — Obfuscates plaintext passwords in the device configuration so they aren't openly readable.
- `banner motd` — Displays a warning message to anyone attempting to access the device.
- `shutdown` — Administratively disables unused switch ports, preventing devices from connecting through them. They can be re-enabled later using `no shutdown`.
