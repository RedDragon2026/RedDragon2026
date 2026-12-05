# Microsoft Entra ID & Azure Security Lab

**Status:** In progress

I worked on a lab that brings together identity administration, Azure infrastructure as code, and security monitoring. I used Microsoft Graph PowerShell to draft repeatable identity setup, Bicep to define the Azure environment, and KQL to investigate sign-in activity.

## Lab design

| Component | Scope |
| --- | --- |
| Identity setup | Draft Graph PowerShell script for lab users, department groups, and role-assignable groups. Three Conditional Access policies are designed to start in report-only mode. The design includes a separate emergency access account. |
| Azure infrastructure | Draft Bicep template for a virtual network and network security group, a Windows Server VM, a Log Analytics workspace, Microsoft Sentinel, storage, and a Key Vault using Azure RBAC. The template design includes diagnostics, a workspace ingestion cap, and policies for region and owner tags. |
| Security monitoring | Six draft Sentinel analytics rules cover repeated sign-in failures, password spray, sign-ins from multiple countries, repeated RDP failures, role assignments, and Conditional Access policy changes. The draft pack also includes 14 KQL queries for identity, Microsoft 365, Key Vault, and ingestion review. |

## Troubleshooting case

I entered a failed sign-in query in Azure Cloud Shell with PowerShell selected. PowerShell treated `SigninLogs` as a command and returned a command-not-found error. A later Azure CLI attempt stopped when PowerShell parsed the angle brackets in a workspace ID placeholder.

For the next run, the query belongs in the Azure Logs editor or in an Azure CLI query command with the actual Log Analytics workspace ID. The two shell errors occurred before the query could return sign-in data. The [Microsoft Sentinel Detection Lab](https://github.com/RedDragon2026/azure-sentinel-detection-lab) documents the query and the troubleshooting in more detail.

## Validation pending

- Verify the Bicep deployment and confirm the required log tables receive data.
- Review the report-only Conditional Access results for a test user.
- Capture a successful KQL run and redact account and tenant details before publishing evidence.
