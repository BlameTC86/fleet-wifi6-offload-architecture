# Network Design Specification

## Physical Network Topology

### Core Network
```
Internet Gateway (10 GbE)
    ↓
Core Router
    ↓
Distribution Switches (10 GbE)
    ↓
Access Switches (Multi-Gigabit PoE+)
    ↓
Wi-Fi 6 Access Points
    ↓
Transport Vehicles
```

### VLAN Configuration
```
VLAN ID   Purpose           Network          Gateway
-------   -------           -------          -------
100       Management        192.168.100.0/24    192.168.100.1
200       Vehicle Offload   192.168.200.0/23   192.168.200.1
300       Storage           192.168.30.0/24     192.168.30.1
400       Guest             192.168.40.0/24    192.168.40.1
```

### Wireless Network
```
SSID: Transport-Offload
Security: WPA3-Enterprise
Band: 5 GHz primary, 2.4 GHz fallback
Channel Width: 80 MHz
MIMO: 4x4
Max Clients: 256 per AP
```

## Equipment Specifications

### Access Points
```
Model: Wi-Fi 6 Enterprise AP
Radio: Dual-band 2.4/5 GHz
MIMO: 4x4
Max Speed: 2.4 Gbps
PoE: 802.3at (30W)
Mounting: Ceiling/wall
Environment: -20°C to 50°C
```

### Switches
```
Model: Managed Multi-Gigabit PoE+ Switch
Ports: 24 x Multi-Gigabit (2.5GbE/5GbE), 4 x SFP+
PoE Budget: 400W total
Management: Web/CLI/SNMP
Stacking: Yes
```

### Storage Server
```
Chassis: 4U rackmount
CPU: 2 x Intel Xeon Silver
RAM: 64 GB ECC DDR4
Storage: 8 x 3.5" bays
RAID: Hardware RAID card
Network: 2 x 10GbE SFP+
```

## Deployment Guidelines

### Site Survey
1. Conduct wireless site survey
2. Identify interference sources
3. Plan AP placement
4. Validate coverage

### Installation
1. Install network infrastructure
2. Configure VLANs
3. Deploy wireless network
4. Configure storage system

### Testing
1. Validate wireless coverage
2. Test data transfer speeds
3. Verify storage performance
4. Conduct stress testing