# Small Office Network — Staff and Guest VLANs

A Cisco Packet Tracer lab built from a new file with an ISR4331 router, a Catalyst 2960 switch, four PCs, and a shared printer. The lab uses two VLANs, separate DHCP pools, and an inbound IPv4 ACL to protect Staff resources from Guest traffic.

## Topology

![Packet Tracer topology showing VLAN 10 Staff and VLAN 20 Guest](images/topology.png)

The trunk links Router0 Gi0/0/0 to Switch0 Gi0/1. Each PC and the printer connect to a switch access port in their assigned VLAN.

| VLAN | Devices | Subnet | Gateway | DHCP range |
|---|---|---|---|---|
| 10 — STAFF | PC0, PC1, Printer0 | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.100–192.168.10.149 |
| 20 — GUEST | PC2, PC3 | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.100–192.168.20.149 |

The screenshot labels Printer0 as **192.168.10.101**. Verify its live address before testing. For a static printer address, use **192.168.10.10/24**, gateway **192.168.10.1**, then update the topology label. That static address is outside the Staff DHCP pool.

## Reproduce the lab

1. Create VLANs 10 and 20, assign the access ports, and allow both VLANs on the trunk.
2. Configure the two 802.1Q router subinterfaces and the Staff and Guest DHCP pools.
3. Set the PCs to DHCP and use `ipconfig` to check their addresses and gateways.
4. Apply `GUEST-IN` inbound on the Guest subinterface. Its first rule denies IPv4 traffic destined for the Staff subnet. Its next rule permits remaining IPv4 traffic.
5. Run the tests below and save the Packet Tracer project.

See the [command cheat sheet](CHEATSHEET.md) for the complete CLI sequence, command definitions, and the ACL repair from this lab.

## Verification

| Source | Test | Expected | Observed |
|---|---|---|---|
| Guest PC2 | Ping 192.168.20.1 | Replies | Pending |
| Guest PC2 | Ping Printer0 before applying the ACL, if captured | Replies | Pending |
| Guest PC2 | Ping Printer0 with the ACL active | Blocked | Pending |
| Guest PC2 | Ping Staff PC0 at its current IPv4 address | Blocked | Pending |
| Staff PC0 | Ping Printer0 | Replies | Pending |
| Router0 | Run `show access-lists` after blocked pings | Staff deny matches increase, if displayed | Pending |

Use the same printer IP for the Guest and Staff tests. Record your actual replies or loss in the table and add the corresponding screenshots.

## Troubleshooting note

I found an earlier permit-all rule above the Staff deny. Since the ACL uses the first matching rule, that order bypassed the Staff block. The corrected order puts the Staff deny before the permit-all.
