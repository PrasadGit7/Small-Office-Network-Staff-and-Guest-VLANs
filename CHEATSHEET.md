# Staff and Guest VLAN Command Cheat Sheet

Run each block on the device named in its heading. Enter the configuration blocks in order, using either the fresh ACL setup or the repair instructions as appropriate. On an initial setup prompt, answer `no` to open the CLI.

## Switch0 — VLANs, access ports, and trunk

Open Switch0 → CLI. The example groups Fa0/1–3 for Staff and Fa0/4–5 for Guests, with Gi0/1 as the router uplink. Check the cable labels before applying the ranges.

```text
enable
configure terminal
vlan 10
name STAFF
exit
vlan 20
name GUEST
exit
interface range FastEthernet0/1 - 3
switchport mode access
switchport access vlan 10
exit
interface range FastEthernet0/4 - 5
switchport mode access
switchport access vlan 20
exit
interface GigabitEthernet0/1
switchport mode trunk
switchport trunk allowed vlan 10,20
exit
end
```

| Command | What it does |
|---|---|
| `enable` | Enters privileged EXEC mode (`#`). |
| `configure terminal` | Enters global configuration mode. |
| `vlan 10` | Creates or opens VLAN 10. |
| `name STAFF` | Labels VLAN 10 STAFF. |
| `exit` | Goes back one CLI mode. |
| `vlan 20` | Creates or opens VLAN 20. |
| `name GUEST` | Labels VLAN 20 GUEST. |
| `interface range FastEthernet0/1 - 3` | Selects three Staff switch ports together. |
| `switchport mode access` | Makes the selected ports access ports for end devices. |
| `switchport access vlan 10` | Assigns the selected ports to Staff VLAN 10. |
| `interface range FastEthernet0/4 - 5` | Selects both Guest switch ports. |
| `switchport access vlan 20` | Assigns the selected ports to Guest VLAN 20. |
| `interface GigabitEthernet0/1` | Selects the switch port connected to Router0. |
| `switchport mode trunk` | Makes the uplink a trunk that can carry multiple VLANs. |
| `switchport trunk allowed vlan 10,20` | Limits the trunk to VLANs 10 and 20. |
| `end` | Returns directly to privileged EXEC mode. |

## Router0 — Staff and Guest gateways

Open Router0 → CLI. Your screenshot shows the cable on Gi0/0/0.

```text
enable
configure terminal
interface GigabitEthernet0/0/0
no shutdown
exit
interface GigabitEthernet0/0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit
interface GigabitEthernet0/0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit
end
```

| Command | What it does |
|---|---|
| `enable` | Enters privileged EXEC mode (`#`). |
| `configure terminal` | Enters global configuration mode. |
| `interface GigabitEthernet0/0/0` | Selects the physical router uplink. |
| `no shutdown` | Enables the physical interface. |
| `exit` | Goes back one CLI mode. |
| `interface GigabitEthernet0/0/0.10` | Creates or selects the logical interface for Staff. |
| `encapsulation dot1Q 10` | Associates the subinterface with 802.1Q-tagged VLAN 10 traffic. |
| `ip address 192.168.10.1 255.255.255.0` | Sets the Staff gateway address and /24 mask. |
| `interface GigabitEthernet0/0/0.20` | Creates or selects the logical interface for Guests. |
| `encapsulation dot1Q 20` | Associates the subinterface with 802.1Q-tagged VLAN 20 traffic. |
| `ip address 192.168.20.1 255.255.255.0` | Sets the Guest gateway address and /24 mask. |
| `end` | Returns directly to privileged EXEC mode. |

## Router0 — DHCP for both VLANs

Run from Router#. Then choose DHCP on each PC under Desktop → IP Configuration. A PC with an old lease can switch to Static and back to DHCP to request a fresh one.

```text
configure terminal
ip dhcp excluded-address 192.168.10.1 192.168.10.99
ip dhcp excluded-address 192.168.10.150 192.168.10.254
ip dhcp pool STAFF
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
exit
ip dhcp excluded-address 192.168.20.1 192.168.20.99
ip dhcp excluded-address 192.168.20.150 192.168.20.254
ip dhcp pool GUEST
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
exit
end
```

| Command | What it does |
|---|---|
| `configure terminal` | Enters global configuration mode. |
| `ip dhcp excluded-address 192.168.10.1 192.168.10.99` | Keeps the lower Staff range out of DHCP, including the gateway and proposed static printer address. |
| `ip dhcp excluded-address 192.168.10.150 192.168.10.254` | Keeps the upper Staff range out of DHCP, leaving .100–.149 available. |
| `ip dhcp pool STAFF` | Creates or opens the Staff DHCP pool. |
| `network 192.168.10.0 255.255.255.0` | Defines the Staff subnet served by this pool. |
| `default-router 192.168.10.1` | Supplies the Staff gateway to DHCP clients. |
| `exit` | Goes back one CLI mode. |
| `ip dhcp excluded-address 192.168.20.1 192.168.20.99` | Keeps the lower Guest range out of DHCP, including its gateway. |
| `ip dhcp excluded-address 192.168.20.150 192.168.20.254` | Keeps the upper Guest range out of DHCP, leaving .100–.149 available. |
| `ip dhcp pool GUEST` | Creates or opens the Guest DHCP pool. |
| `network 192.168.20.0 255.255.255.0` | Defines the Guest subnet served by this pool. |
| `default-router 192.168.20.1` | Supplies the Guest gateway to DHCP clients. |
| `end` | Returns directly to privileged EXEC mode. |

## Router0 — guest isolation ACL

On a fresh configuration, enter these rules in order. Run the guest-to-printer baseline ping before applying the ACL if you want to capture a before-and-after comparison.

```text
configure terminal
ip access-list extended GUEST-IN
deny ip any 192.168.10.0 0.0.0.255
permit ip any any
exit
interface GigabitEthernet0/0/0.20
ip access-group GUEST-IN in
exit
end
```

| Command | What it does |
|---|---|
| `configure terminal` | Enters global configuration mode. |
| `ip access-list extended GUEST-IN` | Creates or opens the named extended IPv4 ACL. |
| `deny ip any 192.168.10.0 0.0.0.255` | Blocks IPv4 traffic destined for the Staff /24. The wildcard 0.0.0.255 matches any last octet. |
| `permit ip any any` | Allows remaining IPv4 traffic, including Guest DHCP and access to the Guest gateway. |
| `exit` | Goes back one CLI mode. |
| `interface GigabitEthernet0/0/0.20` | Creates or selects the logical interface for Guests. |
| `ip access-group GUEST-IN in` | Applies the ACL to IPv4 packets entering the router from the Guest VLAN. |
| `end` | Returns directly to privileged EXEC mode. |

## Router0 — repair the ACL seen in this lab

Use this block only when the existing ACL has the mistaken deny at 10, permit-all at 20, and correct Staff deny at 30. Rules are checked in order and the first match wins.

```text
configure terminal
ip access-list extended GUEST-IN
no 10
40 permit ip any any
no 20
end
show access-lists
```

| Command | What it does |
|---|---|
| `configure terminal` | Enters global configuration mode. |
| `ip access-list extended GUEST-IN` | Creates or opens the named extended IPv4 ACL. |
| `no 10` | Deletes the incorrect entry at sequence 10. |
| `40 permit ip any any` | Adds the permit-all at sequence 40, below the correct deny at 30. |
| `no 20` | Deletes the earlier permit-all so it can no longer bypass the deny at 30. |
| `end` | Returns directly to privileged EXEC mode. |
| `show access-lists` | Displays ACL rules in order and match counts when available. After repair, the Staff deny should precede the permit-all. |

## Verification and saving

Run the switch and router checks at their privileged prompts. Run the PC commands under Desktop → Command Prompt.

| Command | What it does |
|---|---|
| `show vlan brief` | On Switch0, lists VLANs and their access ports. |
| `show interfaces trunk` | On Switch0, shows trunking ports and which VLANs they carry. |
| `show ip interface brief` | On Router0, shows interface addresses and status. Look for both VLAN subinterfaces to be up/up. |
| `show ip dhcp binding` | On Router0, lists leased IP addresses and client identifiers. |
| `show ip interface GigabitEthernet0/0/0.20` | On Router0, confirms GUEST-IN is the inbound access list. |
| `show access-lists` | Displays ACL rules in order and match counts when available. After repair, the Staff deny should precede the permit-all. |
| `ipconfig` | On a PC, displays its IPv4 address, mask, and gateway. |
| `ping 192.168.20.1` | From a Guest PC, checks whether its gateway responds. |
| `ping 192.168.10.101` | From Guest PC2 and Staff PC0, tests the printer at the address shown in the topology. Use its actual IP if it changed. |
| `ping 192.168.10.100` | From Guest PC2, tests the Staff PC0 address shown in the topology. Confirm the address on PC0 first. |
| `ping 192.168.10.10` | Use this printer test if Printer0 was configured with the proposed static IP. |
| `copy running-config startup-config` | On both network devices, saves the active configuration. Press Enter at the destination filename prompt, then save the Packet Tracer file. |

## Commands and variants from troubleshooting

| Command | What it does |
|---|---|
| `interface FastEthernet0/1` | Example of selecting one switch port when the ports for a VLAN are spread out. Follow it with the access-mode and VLAN commands. |
| `no ip address` | Removes an old IPv4 address from the physical router uplink when converting the first lab to a trunk. The blank-file build skips this step. |
| `show ac` | Abbreviated form of show access-lists as seen in the lab CLI. Use the full command in your notes. |
| `deny ip any 0.0.0.0 255.255.255.0` | Mistaken ACL entry seen during troubleshooting. An ACL wildcard uses zeros for bits that must match. Use the Staff network and wildcard shown in the correct deny above. |
