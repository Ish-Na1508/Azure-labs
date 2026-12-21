# Azure Lab 01 – Hub-and-Spoke Virtual Networks & VNet Peering

Hands-on lab from Microsoft Learn: **Configure secure access to workloads with Azure virtual networking services**, completed as part of my **AZ-104 (Azure Administrator)** preparation.

## 🎯 Scenario

An organization is migrating a web-based application to Azure. The first step is to build the network foundation:

- Two virtual networks simulating a **hub-and-spoke** architecture: `app-vnet` (spoke) and `hub-vnet` (hub)
- `app-vnet` hosts the application and needs two subnets: **frontend** (web servers) and **backend** (database servers)
- `hub-vnet` only needs a subnet for the **firewall**
- Both networks must communicate **securely and privately** through **VNet peering**
- Both networks must be in the **same region**

## 🏗️ What I built

| Resource | Region | Address space | Subnets |
|---|---|---|---|
| `app-vnet` (spoke) | East US | `10.1.0.0/16` | `frontend` – `10.1.0.0/24`<br>`backend` – `10.1.1.0/24` |
| `hub-vnet` (hub) | East US | `10.0.0.0/16` | `AzureFirewallSubnet` – `10.0.0.0/26` |

**VNet peering** (bidirectional):
- `app-vnet-to-hub`
- `hub-to-app-vnet`
- Status: ✅ **Connected**

All resources were deployed in resource group `RG1` using the Azure portal.

```
        RG1 – East US
┌──────────────────────────┐            ┌──────────────────────────┐
│ app-vnet  10.1.0.0/16    │            │ hub-vnet  10.0.0.0/16    │
│  ├─ frontend 10.1.0.0/24 │◄──peering──►│  └─ AzureFirewallSubnet  │
│  └─ backend  10.1.1.0/24 │            │       10.0.0.0/26        │
└──────────────────────────┘            └──────────────────────────┘
```

## 🧠 Key takeaways

- **CIDR planning matters**: peered networks must have **non-overlapping** address spaces (`10.1.0.0/16` and `10.0.0.0/16`).
- **Segmentation**: separating frontend and backend into different subnets prepares the ground for NSGs and routing through a firewall.
- **Service requirements**: some Azure services need a **dedicated subnet with a fixed name**. Azure Firewall requires `AzureFirewallSubnet` (minimum /26).
- **VNet peering** connects VNets over the Microsoft backbone network. Traffic stays private and never crosses the public internet.
- Peering is **not transitive**. In a hub-and-spoke design, spoke-to-spoke traffic has to go through the hub (for example, via a firewall).
- **Cost awareness**: I deleted the resource group after the lab to avoid unnecessary charges.

## 🔜 Next steps

The next labs in this series build on this foundation: NSGs and ASGs, Azure Firewall with route tables, and Azure Private DNS zones.

## 🛠️ Tools

Microsoft Azure portal · Azure Virtual Network · VNet Peering

## 🔗 Reference

[Microsoft Learn – Lab 01: Virtual networks](https://microsoftlearning.github.io/Configure-secure-access-to-workloads-with-Azure-virtual-networking-services/Instructions/Labs/LAB_01_virtual_networks.html)
