# network-labs

Containerlab topologies for testing network automation tools.

## Labs

| Lab | Description | Devices |
|-----|-------------|---------|
| [evpn-spine-leaf](evpn-spine-leaf/) | EVPN/VXLAN fabric with eBGP underlay | 2 spines, 2 leaves, 2 clients |

## Requirements

- [containerlab](https://containerlab.dev) v0.44+
- Arista cEOS image (or adapt for your vendor)

## Quick Start

```bash
cd evpn-spine-leaf
sudo clab deploy -t topology.yaml

# Wait ~90s for cEOS to boot

# Test with netmodel
netmodel export @all -i inventory.yaml -o ./model/ --structure ansible --dedup

# Test with netsert  
netsert run -i inventory.yaml assertions.yaml

# Cleanup
sudo clab destroy -t topology.yaml
```

## Related Tools

- **[netmodel](https://github.com/ndtobs/netmodel)** — Extract network config to YAML
- **[netsert](https://github.com/ndtobs/netsert)** — Validate network state with assertions

## License

MIT
