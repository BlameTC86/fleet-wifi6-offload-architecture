# Fleet Wi-Fi 6 Offload Architecture

## Project Overview

Architecture for wireless video archive offloading from 157 transport units across ~10,340 m² area using Wi-Fi 6 infrastructure.

## System Requirements

### Fleet Characteristics
- **Total Vehicles**: 157 units
- **Coverage Area**: ~10,340 m² (two main buildings)
- **Parking Time**: 6-8 hours overnight
- **Archive Retention**: 7 calendar days
- **Video Codec**: H.265

### Performance Requirements
- **Data Offload**: Video archive from all vehicles within parking period
- **Network Speed**: Minimum 50 Mbps per vehicle during simultaneous offload
- **Reliability**: 99.9% successful offload rate
- **Security**: Isolated network segment with VLAN segmentation

## Network Architecture

### Physical Layout
```
Building 1 (60 vehicles) ~5,060 m²
  ├── Wi-Fi 6 Access Points: 3 units
  ├── Network Switch: Multi-Gigabit (2.5GbE/5GbE) PoE+
  └── Fiber uplink: 10 GbE

Building 2 (86 vehicles) ~5,280 m²
  ├── Wi-Fi 6 Access Points: 3 units
  ├── Network Switch: Multi-Gigabit (2.5GbE/5GbE) PoE+
  └── Fiber uplink: 10 GbE

Open Area (11 vehicles)
  ├── Outdoor Wi-Fi 6 AP: 2 units
  └── Weatherproof enclosure
```

### VLAN Segmentation
```
VLAN 100: Management (192.168.100.0/24)
VLAN 200: Vehicle Offload (192.168.200.0/23) - 510 addresses
VLAN 300: Storage Network (192.168.30.0/24)
```

## Storage Architecture

### Storage Requirements
- **Daily Archive**: ~3.5 TB
- **7-Day Retention**: ~25 TB
- **Recommended Capacity**: 64 TB usable (RAID 5)
- **Performance**: Minimum 500 MB/s sequential write

### RAID Configuration
```
Array: RAID 5
Disks: 5 x 16 TB Enterprise HDD
Hot Spare: 1 x 16 TB
Usable Capacity: 64 TB
Write Penalty: 4 operations per write
```

### Storage Server Specifications
```
CPU: Intel Xeon 8-core minimum
RAM: 64 GB ECC
Storage Controller: Hardware RAID controller / HBA with Windows Server
Network: Dual 10GbE
OS: Windows Server (Storage Spaces) / TrueNAS SCALE
Filesystem: RAID 5, NTFS/ZFS
```

## Wi-Fi 6 Infrastructure

### Access Point Specifications
```
Standard: Wi-Fi 6 (802.11ax)
Bands: 2.4 GHz & 5 GHz
MIMO: 4x4
Max Clients: 256 per AP
PoE: 802.3at (PoE+)
Mounting: Industrial ceiling/wall
```

### Radio Planning
```
Building 1: 3 APs, 20 vehicles per AP
Building 2: 3 APs, 29 vehicles per AP
Open Area: 2 APs, directional antennas
Channel Planning: Non-overlapping 5 GHz channels
```

## Implementation Phases

### Phase 1: Pilot Deployment
```
Timeline: 2 months
Scope: 1 building, 30 vehicles
CAPEX: Low
Equipment: 2 APs, switches, test storage
Goals: Validate throughput, reliability
```

### Phase 2: Full Deployment
```
Timeline: 4 months
Scope: Complete fleet
CAPEX: Medium
Equipment: 6 APs, full storage, networking
Goals: Production deployment
```

### Phase 3: Enterprise Scale
```
Timeline: 6 months
Scope: Redundant infrastructure
CAPEX: High
Equipment: Industrial APs, redundant storage
Goals: High availability, monitoring
```

## Cost Analysis

### Option 1: Budget/Pilot (CAPEX: Low)
```
Wi-Fi 6 APs: 2 units
Switches: Multi-Gigabit PoE+ switch
Storage: 2 x 16 TB HDD
Equipment list: Access points, switches, test storage
```

### Option 2: Optimal/Full Fleet (CAPEX: Medium)
```
Wi-Fi 6 APs: 6 units
Switches: 2 Multi-Gigabit switches + fiber optics
Storage: 5 x 16 TB RAID 5
Equipment list: Access points, network infrastructure, storage array
```

### Option 3: Enterprise (CAPEX: High)
```
Industrial APs: 8 units
Enterprise switches: 3 units
Storage: 8 x 18 TB RAID 6 + hot spare
Equipment list: Industrial access points, redundant switches, enterprise storage
```

## System Architecture Diagram

```mermaid
graph TD
    TC[Transport Vehicles] --> AP[Wi-Fi 6 Access Points]
    AP --> SW[Multi-Gigabit PoE+ Switch<br/>VLAN 200]
    SW --> GW[10GbE Uplink]
    GW --> SRV[Storage Server<br/>VLAN 300]
    SRV --> ST[RAID 5 Storage Array]
    
    MGMT[Management Network<br/>VLAN 100] --> SW
    MGMT --> SRV
```

## Technical Considerations

### Network Design
- Isolated VLAN for vehicle communication
- DHCP server for automatic IP assignment
- QoS for video traffic prioritization
- Bandwidth monitoring and throttling

### Security Measures
- Network segmentation
- MAC address filtering (optional)
- WPA3 Enterprise authentication
- Regular security audits

### Monitoring & Management
- Centralized controller for AP management
- SNMP monitoring
- Alerting for network issues
- Performance metrics collection

## Success Metrics

### Technical Metrics
- Offload success rate: >99%
- Average transfer speed: >50 Mbps per vehicle
- Network uptime: 99.9%
- Storage availability: 99.99%

### Business Metrics
- Reduction in manual data collection time
- Improved data integrity
- Compliance with data retention policies
- Scalability for fleet expansion

## Risk Mitigation

### Technical Risks
1. **Interference**: Site survey and proper channel planning
2. **Capacity**: Overprovision by 20%
3. **Hardware Failure**: RAID protection, spare equipment
4. **Network Issues**: Redundant paths, monitoring

### Operational Risks
1. **Staff Training**: Comprehensive documentation and training
2. **Maintenance**: Regular maintenance schedule
3. **Support**: Vendor support contracts
4. **Documentation**: Complete network documentation

## Future Enhancements

### Short-term (6-12 months)
- Mobile app for monitoring
- Predictive maintenance alerts
- Enhanced reporting

### Medium-term (12-24 months)
- 5G integration
- Edge computing for analytics
- AI-based anomaly detection

### Long-term (24+ months)
- Autonomous data management
- Integration with fleet management systems
- Cloud backup options