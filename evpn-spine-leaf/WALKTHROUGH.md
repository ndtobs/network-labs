# OpenConfig Network Automation Walkthrough

This walkthrough demonstrates the full netmodel → netpush → netsert workflow.

## Prerequisites

```bash
# Install the tools
go install github.com/ndtobs/netmodel/cmd/netmodel@latest
go install github.com/ndtobs/netpush/cmd/netpush@latest
go install github.com/ndtobs/netsert/cmd/netsert@latest

# Deploy the lab
cd ~/projects/network-labs/evpn-spine-leaf
sudo clab deploy -t topology.yaml

# Wait ~90s for cEOS to boot
```

## Step 1: Extract Current Config

```bash
# Export all devices with deduplication
netmodel export @all -i inventory.yaml -o ./model/ --structure ansible --dedup
```

This creates:
```
model/
├── group_vars/
│   ├── all.yaml        # Config common to ALL devices
│   ├── spine.yaml      # Spine-specific config
│   └── leaf.yaml       # Leaf-specific config
└── host_vars/
    ├── spine1/
    │   ├── bgp.yaml
    │   └── interfaces.yaml
    ├── spine2/
    ├── leaf1/
    └── leaf2/
```

## Step 2: View the Data Model

```bash
# See what's common to all leaves
cat model/group_vars/leaf.yaml

# See leaf1's specific config
cat model/host_vars/leaf1/bgp.yaml
```

## Step 3: Validate Current State

```bash
# Run assertions against all devices
netsert run -i inventory.yaml assertions.yaml
```

## Step 4: Make a Change

Let's add a new NTP server to all devices.

```bash
# Edit common config
cat >> model/group_vars/all.yaml << 'EOF'
system:
  ntp:
    servers:
      - address: 10.0.0.100
        prefer: true
      - address: 10.0.0.101
EOF
```

## Step 5: Preview Changes

```bash
# See what would change (dry run)
netpush sync ./model/ -i inventory.yaml --dry-run
```

Output:
```
=== spine1 (clab-evpn-lab-spine1:6030) ===
Dry run - would apply:
  ADD: /system/ntp

=== spine2 (clab-evpn-lab-spine2:6030) ===
Dry run - would apply:
  ADD: /system/ntp
...
```

## Step 6: Apply Changes

```bash
# Apply to all devices
netpush sync ./model/ -i inventory.yaml
```

## Step 7: Validate Changes

```bash
# Confirm NTP is configured
netsert run -i inventory.yaml assertions.yaml
```

## Step 8: Remove a BGP Peer

Let's remove a neighbor from leaf1.

```bash
# Edit leaf1's BGP config - remove a neighbor
vim model/host_vars/leaf1/bgp.yaml

# Preview the delete
netpush sync ./model/host_vars/leaf1/ -t clab-evpn-lab-leaf1:6030 --dry-run -u admin -P admin -k

# Apply
netpush sync ./model/host_vars/leaf1/ -t clab-evpn-lab-leaf1:6030 -u admin -P admin -k
```

## Step 9: Rollback (Manual)

If something goes wrong:

```bash
# Re-export from device to get current state
netmodel export @all -i inventory.yaml -o ./model-backup/ --structure ansible

# Or restore from git
git checkout model/
```

## Full Workflow Summary

```bash
# 1. Extract
netmodel export @all -i inventory.yaml -o ./model/ --structure ansible --dedup

# 2. Edit
vim model/group_vars/all.yaml  # or host_vars/<device>/

# 3. Preview
netpush sync ./model/ -i inventory.yaml --dry-run

# 4. Apply
netpush sync ./model/ -i inventory.yaml

# 5. Validate
netsert run -i inventory.yaml assertions.yaml

# 6. Commit
git add model/ && git commit -m "Add NTP servers"
```

## Cleanup

```bash
sudo clab destroy -t topology.yaml
```
