# Build a Virtual Private Cloud (AZURE Vnet) 
A hands-on cloud networking project demonstrating how to create and configure from Scratch and deploy, secure, connect, monitor, and test an Azure Virtual Network.

## Architecture Diagram

![Architecture](architecture.png)

---

## Project Overview

This project demonstrates:

- Azure Resource Group
- Azure Virtual Network
- Public subnet
- Private subnet
- Network Security Groups
- Linux Virtual Machines
- VNet Peering
- Azure Network Watcher
- Azure Monitor
- Log Analytics
- Azure Blob Storage
- Private Endpoint
- Private DNS
- Terraform
- Azure CLI

---

## What this project teaches

### 1. Set up the VNet

- Resource group
- Primary VNet: `10.10.0.0/16`
- Peer VNet: `10.20.0.0/16`
- Dedicated subnets
- NSGs
- NAT Gateway
- Private DNS

### 2. VNet traffic flow and security

The private application subnet has:

- No public IP on the VM
- Default outbound access disabled
- NAT Gateway for explicit outbound Internet connectivity
- NSG rules for controlled traffic
- Storage service endpoint
- Private Endpoint for Blob Storage

Traffic is controlled using Azure routing, NSGs, NAT, service endpoints and Private Link.

### 3. Private subnet

`10.10.1.0/24` is configured with:

```hcl
default_outbound_access_enabled = false
```

This prevents the subnet from relying on Azure's default outbound access. The NAT Gateway provides explicit outbound connectivity instead.


### 5. Connectivity tests

After deployment, use:

```bash
az vm run-command invoke \
  --resource-group <resource-group> \
  --name <vm-name> \
  --command-id RunShellScript \
  --scripts "ip addr; ip route; curl -I https://www.microsoft.com"
```

For peering:

```bash
az vm run-command invoke \
  --resource-group <resource-group> \
  --name <vm-name> \
  --command-id RunShellScript \
  --scripts "ping -c 4 <peer-vm-private-ip>"
```

For Blob Private Endpoint DNS:

```bash
az vm run-command invoke \
  --resource-group <resource-group> \
  --name <vm-name> \
  --command-id RunShellScript \
  --scripts "getent hosts <storage-account>.blob.core.windows.net"
```

### 6. VNet peering

The project creates:

- `primary-to-peer`
- `peer-to-primary`

Both use:

```hcl
allow_virtual_network_access = true
allow_forwarded_traffic      = true
```

The VNets use non-overlapping address spaces so private routing can work correctly.

### 7. VNet monitoring with flow logs

The project uses `azurerm_network_watcher_flow_log` against the VNet.

Flow logs are stored in a dedicated Storage Account and can be analyzed with Azure monitoring tooling.

Do not create new NSG flow logs for this project. Microsoft has retired new NSG flow-log creation and recommends VNet flow logs.

### 8. Access Blob Storage from a VNet

Two patterns are included:

#### Pattern A — Service Endpoint

The application subnet has:

```hcl
service_endpoints = ["Microsoft.Storage"]
```

The Storage Account is restricted using a virtual-network rule.

#### Pattern B — Private Endpoint

The private-endpoint subnet contains a private IP for Blob Storage.

Private DNS maps:

```text
<storage-account>.blob.core.windows.net
```

to the private endpoint IP.

For production, the Private Endpoint pattern is the preferred pattern in this lab because it provides private connectivity to the PaaS service.


## Commands used for authentication

- Log in to Azure
```
- az login
```

- Create Service Principal 
```
az ad sp create-for-rbac -n az-demo --role="Contributor" --scopes="/subscriptions/$SUBSCRIPTION_ID"
```
Note: Use the values generated here to export the variables in the next step

- Set env vars so that the service principal is used for authentication

```
export ARM_CLIENT_ID=""
export ARM_CLIENT_SECRET=""
export ARM_SUBSCRIPTION_ID=""
export ARM_TENANT_ID=""
```

## Deploy

```bash
cd terraform

terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
```

Review the plan carefully before applying.

## Get outputs

```bash
terraform output
```


## Test private VM outbound connectivity

The VM has no public IP. Use Azure Run Command:

```bash
az vm run-command invoke \
  --resource-group "$(terraform output -raw primary_resource_group_name)" \
  --name "$(terraform output -raw primary_vm_name)" \
  --command-id RunShellScript \
  --scripts "curl -4 https://ifconfig.me"
```

The response should show the NAT Gateway public IP.

## Test VNet peering

Get the peer VM IP:

```bash
terraform output peer_vm_private_ip
```

Then:

```bash
az vm run-command invoke \
  --resource-group "$(terraform output -raw primary_resource_group_name)" \
  --name "$(terraform output -raw primary_vm_name)" \
  --command-id RunShellScript \
  --scripts "ping -c 4 $(terraform output -raw peer_vm_private_ip)"
```

## Test Blob access

For the Private Endpoint:

```bash
az vm run-command invoke \
  --resource-group "$(terraform output -raw primary_resource_group_name)" \
  --name "$(terraform output -raw primary_vm_name)" \
  --command-id RunShellScript \
  --scripts "getent hosts $(terraform output -raw storage_account_blob_hostname)"
```

Expected result: the Blob hostname resolves to a private VNet IP.



## Cleanup

When finished:

```bash
terraform destroy
```

---

<div align="center">

**If this project helped you, give the repo a ⭐. It helps more people find it.**

Built with ❤️ by **Saranjib Kuanar**

</div>


