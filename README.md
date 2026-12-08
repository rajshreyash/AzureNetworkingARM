# Azure Networking ARM Template

This project contains an Azure Resource Manager (ARM) template that prepares the networking foundation for an Azure App Service Web App and Azure SQL Managed Instance architecture.

## Architecture

The template creates the following Azure networking resources:

- One Azure Virtual Network
- One dedicated App Service VNet integration subnet
- One dedicated Azure SQL Managed Instance subnet
- One Network Security Group for the SQL Managed Instance subnet
- One route table for the SQL Managed Instance subnet
- Service delegations for both subnets

## Network Design

```text
application-vnet
Address space: 10.0.0.0/16
│
├── appservice-integration-subnet
│   ├── Address prefix: 10.0.1.0/26
│   └── Delegation: Microsoft.Web/serverFarms
│
└── sqlmi-subnet
    ├── Address prefix: 10.0.2.0/24
    ├── Delegation: Microsoft.Sql/managedInstances
    ├── Network Security Group: sqlmi-nsg
    └── Route table: sqlmi-route-table
```

The subnet ranges are contained within the Virtual Network address space and do not overlap.

## Resource Details

### Virtual Network

| Setting       | Value              |
| ------------- | ------------------ |
| Name          | `application-vnet` |
| Address space | `10.0.0.0/16`      |
| Location      | `Central India`    |

### App Service Integration Subnet

| Setting        | Value                                 |
| -------------- | ------------------------------------- |
| Name           | `appservice-integration-subnet`       |
| Address prefix | `10.0.1.0/26`                         |
| Delegation     | `Microsoft.Web/serverFarms`           |
| Purpose        | App Service regional VNet integration |

The App Service subnet is dedicated to App Service VNet integration. It prepares the network for a future Web App to reach private resources inside the Virtual Network.

The `/26` range provides 64 total IPv4 addresses and allows more capacity for application scaling than the minimum `/28` subnet.

### SQL Managed Instance Subnet

| Setting                | Value                                           |
| ---------------------- | ----------------------------------------------- |
| Name                   | `sqlmi-subnet`                                  |
| Address prefix         | `10.0.2.0/24`                                   |
| Delegation             | `Microsoft.Sql/managedInstances`                |
| Network Security Group | `sqlmi-nsg`                                     |
| Route table            | `sqlmi-route-table`                             |
| Purpose                | Dedicated subnet for Azure SQL Managed Instance |

The SQL Managed Instance subnet is separate from the App Service integration subnet. It uses a `/24` prefix to provide capacity for SQL Managed Instance infrastructure, scaling, maintenance, and future changes.

## Network Security Group

The template creates:

```text
sqlmi-nsg
```

The NSG is associated only with `sqlmi-subnet`.

No custom security rules are currently defined because application traffic requirements, administrator source ranges, corporate network ranges, and firewall requirements have not yet been provided.

Azure SQL Managed Instance service-aided subnet configuration can maintain service-required network rules through its network intent policy when the delegated subnet is used.

## Route Table

The template creates:

```text
sqlmi-route-table
```

The route table is associated only with `sqlmi-subnet`.

No custom user-defined routes are currently configured because no Azure Firewall, VPN Gateway, ExpressRoute, network virtual appliance, or on-premises routing requirement has been specified.

Azure SQL Managed Instance service-aided subnet configuration can maintain service-required routes through its network intent policy.

## Service Delegations

### App Service delegation

```text
Microsoft.Web/serverFarms
```

This delegation prepares the App Service integration subnet for regional VNet integration.

### SQL Managed Instance delegation

```text
Microsoft.Sql/managedInstances
```

This delegation prepares the SQL MI subnet for an Azure SQL Managed Instance deployment.

## Project Structure

```text
AzureNetworkingARM
├── .gitignore
├── azuredeploy.json
├── azuredeploy.parameters.json
└── README.md
```

## Files

### `azuredeploy.json`

Defines:

- Virtual Network
- App Service integration subnet
- SQL Managed Instance subnet
- App Service subnet delegation
- SQL Managed Instance subnet delegation
- SQL MI Network Security Group
- SQL MI route table
- Resource dependencies
- Deployment outputs

### `azuredeploy.parameters.json`

Supplies deployment values for:

- Azure region
- Virtual Network name
- Virtual Network address space
- App Service subnet name and address prefix
- SQL Managed Instance subnet name and address prefix
- SQL MI Network Security Group name
- SQL MI route-table name

## Deployment Outputs

After a successful deployment, the template returns:

- Virtual Network name
- Virtual Network resource ID
- App Service subnet name
- App Service subnet resource ID
- SQL Managed Instance subnet name
- SQL Managed Instance subnet resource ID
- SQL MI Network Security Group resource ID
- SQL MI route-table resource ID

These outputs can be referenced by later application and database deployments.

## Local Validation

Both ARM JSON files were checked for valid JSON syntax using PowerShell:

```powershell
Get-Content .\azuredeploy.json -Raw |
    ConvertFrom-Json |
    Out-Null

Get-Content .\azuredeploy.parameters.json -Raw |
    ConvertFrom-Json |
    Out-Null
```

No JSON syntax errors were detected.

This local validation confirms JSON structure only. It does not replace Azure Resource Manager preflight validation.

## Deployment Prerequisites

A deployment requires:

- An active Azure subscription
- An existing Azure resource group
- Permission to deploy networking resources
- Registration of the required Azure resource providers
- Azure CLI, Azure PowerShell, Azure Cloud Shell, or Azure portal access

Relevant resource providers include:

```text
Microsoft.Network
Microsoft.Web
Microsoft.Sql
```

## Azure CLI Validation

When an active Azure subscription and resource group are available, validate the template before deployment:

```powershell
az deployment group validate `
    --resource-group <resource-group-name> `
    --template-file .\azuredeploy.json `
    --parameters .\azuredeploy.parameters.json
```

Replace `<resource-group-name>` with the target resource group.

## Azure CLI Deployment

```powershell
az deployment group create `
    --name networking-deployment `
    --resource-group <resource-group-name> `
    --template-file .\azuredeploy.json `
    --parameters .\azuredeploy.parameters.json
```

## Azure PowerShell Deployment

```powershell
New-AzResourceGroupDeployment `
    -Name "networking-deployment" `
    -ResourceGroupName "<resource-group-name>" `
    -TemplateFile ".\azuredeploy.json" `
    -TemplateParameterFile ".\azuredeploy.parameters.json"
```

## Current Deployment Status

The template was created and locally validated as a practice assignment.

The infrastructure has not been deployed because an active Azure subscription is currently unavailable. Azure-side validation is still required before using the template in an actual environment.

## Planned Next Phases

After successful networking deployment, the remaining architecture can be implemented in this order:

1. Deploy Azure SQL Managed Instance into `sqlmi-subnet`.
2. Configure SQL authentication or Microsoft Entra authentication.
3. Create an App Service Plan.
4. Create an Azure Web App.
5. Connect the Web App to `appservice-integration-subnet`.
6. Configure the application connection to SQL Managed Instance.
7. Store credentials and secrets in Azure Key Vault.
8. Add monitoring through Azure Monitor and Application Insights.
9. Configure application deployment using GitHub Actions or Azure DevOps.
10. Perform connectivity, security, and application deployment testing.

## Security Notes

- No passwords, tokens, or application secrets are stored in the template.
- The SQL MI subnet has a dedicated NSG and route table.
- The two workload subnets are separated.
- Custom NSG rules should be added only after the required traffic flows and trusted source ranges are confirmed.
- Custom routes should be added only after the routing architecture is confirmed.
- Production deployments should use approved naming, addressing, security, monitoring, and governance standards.
