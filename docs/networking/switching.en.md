

# Cisco Switching

## VLAN Configuration

A Virtual LAN (VLAN) is used to logically separate devices within a switched network. It allows network administrators to divide a single physical switch into multiple logical broadcast domains.

VLANs improve network segmentation, simplify network management, and help isolate network traffic.

### Configuration

The following example creates VLAN 10 and assigns switch port GigabitEthernet 0/1 as an access port.

```cisco
enable
configure terminal

vlan 10
 name MANAGEMENT
 exit

interface gigabitEthernet 0/1
 switchport mode access
 switchport access vlan 10
 exit

end
```

### Command Explanation

| Command | Description |
|---|---|
| `enable` | Enters privileged EXEC mode |
| `configure terminal` | Enters global configuration mode |
| `vlan 10` | Creates VLAN 10 |
| `name MANAGEMENT` | Assigns a name to VLAN 10 |
| `interface gigabitEthernet 0/1` | Selects the switch interface |
| `switchport mode access` | Configures the interface as an access port |
| `switchport access vlan 10` | Assigns the interface to VLAN 10 |
| `end` | Returns to privileged EXEC mode |

### Verification

Use the following commands to verify the VLAN configuration:

```cisco
show vlan brief
show interfaces gigabitEthernet 0/1 switchport
```

These commands display the VLAN database and the switchport configuration.

