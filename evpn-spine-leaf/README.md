# EVPN Spine-Leaf Lab

A 2-spine, 2-leaf EVPN/VXLAN fabric with eBGP underlay.

## Topology

```
                   ┌─────────┐     ┌─────────┐
                   │ spine1  │     │ spine2  │
                   │ AS65000 │     │ AS65000 │
                   └────┬────┘     └────┬────┘
                     eth1│eth2       eth1│eth2
                        ╲│╱             ╲│╱
                   ┌─────┼───────────────┼─────┐
                   │     │               │     │
                 eth1  eth2            eth1  eth2
                ┌──┴──┐              ┌──┴──┐
                │leaf1│              │leaf2│
                │65001│              │65002│
                └──┬──┘              └──┬──┘
                 eth3                  eth3
                   │                     │
              ┌────┴────┐          ┌────┴────┐
              │ client1 │          │ client2 │
              │10.10.10.1│         │10.10.10.2│
              └─────────┘          └─────────┘
```

## Features

- **Underlay:** eBGP (spines AS65000, leaf1 AS65001, leaf2 AS65002)
- **Overlay:** EVPN with spines as route servers
- **VXLAN:** L2VNI for client connectivity
- **Clients:** Linux containers for traffic testing

## Deploy

```bash
sudo clab deploy -t topology.yaml
# Wait ~90s for cEOS boot
```

## Test Connectivity

```bash
# Ping between clients (over VXLAN)
docker exec -it clab-evpn-lab-client1 ping 10.10.10.2

# Check BGP on a leaf
docker exec -it clab-evpn-lab-leaf1 Cli -c "show bgp summary"

# Check EVPN routes
docker exec -it clab-evpn-lab-leaf1 Cli -c "show bgp evpn"
```

## Use with netmodel

```bash
# Export all devices
netmodel export @all -i inventory.yaml -o ./model/ --structure ansible

# Export with deduplication (extracts common config)
netmodel export @all -i inventory.yaml -o ./model/ --structure ansible --dedup
```

## Use with netsert

```bash
# Run assertions
netsert run -i inventory.yaml assertions.yaml

# Run only against spines
netsert run -i inventory.yaml -g spine assertions.yaml
```

## Cleanup

```bash
sudo clab destroy -t topology.yaml
```

## IP Addressing

| Device | Loopback0 | AS |
|--------|-----------|-----|
| spine1 | 10.255.0.1/32 | 65000 |
| spine2 | 10.255.0.2/32 | 65000 |
| leaf1 | 10.255.1.1/32 | 65001 |
| leaf2 | 10.255.1.2/32 | 65002 |

| Link | Subnet |
|------|--------|
| spine1-leaf1 | 10.0.0.0/31 |
| spine1-leaf2 | 10.0.0.2/31 |
| spine2-leaf1 | 10.0.0.4/31 |
| spine2-leaf2 | 10.0.0.6/31 |
