# Deploying Virtual Machines in an Azure Availability Set

## Objective

Configure high availability for Azure compute workloads by deploying two Linux virtual machines into an availability set, distributing them across separate fault domains and update domains.

## Resources Created

- Availability set `vmset` with 2 fault domains, 5 update domains, aligned SKU
- Virtual machines `VM1` and `VM2`, Standard B2s, Ubuntu 24.04, Central US
- Virtual network `VM1-vnet`, `10.0.0.0/16`, subnet `default`, `10.0.0.0/24`
- Network interfaces `vm1525` (`10.0.0.4`) and `vm2649` (`10.0.0.5`)
- Public IP addresses `VM1-ip` and `VM2-ip`
- Network security groups `VM1-nsg` and `VM2-nsg`, inbound SSH port 22
- ARM template `template.json` at the repository root

## Implementation

### 1. Deploy the availability set and virtual machines

Created availability set `vmset` and deployed `VM1` and `VM2` into it. `VM1` was placed in fault domain 0 and update domain 0, and `VM2` in fault domain 1 and update domain 1.

![Availability set](images/02-availability-set.png)

### 2. Verify VM1

Confirmed `VM1` was Running in Central US with private IP address `10.0.0.4` on network interface `vm1525`.

![VM1 overview](images/03-vm1-overview.png)

### 3. Verify VM2

Confirmed `VM2` was Running in Central US with private IP address `10.0.0.5` on network interface `vm2649`.

![VM2 overview](images/04-vm2-overview.png)

### 4. Review the deployed resources

Reviewed the resource group to confirm the virtual machines, availability set, virtual network, network interfaces, public IP addresses, disks, and network security groups were created in Central US.

![Resource group resources](images/01-resource-group-resources.png)

## Validation

The availability set overview shows both virtual machines Running, separated across fault domains 0 and 1 and update domains 0 and 1, confirming the high availability placement.

## Key Learnings

- Azure availability sets, fault domains, and update domains
- Deploying Linux virtual machines for high availability
- Virtual network, subnet, and network interface configuration
- Network security group rules for SSH access
