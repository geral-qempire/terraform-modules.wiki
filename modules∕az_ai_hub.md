# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "modules_az_ai_hub" {
  source = "git::https://github.com/geral-qempire/terraform-modules.git?ref=modules/az_ai_hub/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.6 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | >= 4.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | >= 4.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [azurerm_machine_learning_workspace.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/machine_learning_workspace) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_application_insights_id"></a> [application\_insights\_id](#input\_application\_insights\_id) | Resource ID of the Application Insights instance. | `string` | n/a | yes |
| <a name="input_key_vault_id"></a> [key\_vault\_id](#input\_key\_vault\_id) | Resource ID of the default key vault. | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure region for the AI Hub. | `string` | n/a | yes |
| <a name="input_name"></a> [name](#input\_name) | Name of the AI Hub workspace. | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Name of the resource group. | `string` | n/a | yes |
| <a name="input_storage_account_id"></a> [storage\_account\_id](#input\_storage\_account\_id) | Resource ID of the default storage account. | `string` | n/a | yes |
| <a name="input_container_registry_id"></a> [container\_registry\_id](#input\_container\_registry\_id) | Resource ID of the container registry. Optional. | `string` | `null` | no |
| <a name="input_description"></a> [description](#input\_description) | Description of the AI Hub workspace. | `string` | `""` | no |
| <a name="input_friendly_name"></a> [friendly\_name](#input\_friendly\_name) | Friendly display name of the AI Hub. | `string` | `""` | no |
| <a name="input_managed_network_isolation_mode"></a> [managed\_network\_isolation\_mode](#input\_managed\_network\_isolation\_mode) | Managed network isolation mode for the hub. | `string` | `"Disabled"` | no |
| <a name="input_public_network_access_enabled"></a> [public\_network\_access\_enabled](#input\_public\_network\_access\_enabled) | Whether public network access is allowed. | `bool` | `true` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags to apply to the AI Hub. | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_id"></a> [id](#output\_id) | Resource ID of the AI Hub workspace. |
| <a name="output_name"></a> [name](#output\_name) | Name of the AI Hub workspace. |
| <a name="output_principal_id"></a> [principal\_id](#output\_principal\_id) | Principal ID of the system-assigned managed identity. |
| <a name="output_workspace_id"></a> [workspace\_id](#output\_workspace\_id) | Immutable workspace ID (GUID). |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-05-12)

- :twisted_rightwards_arrows:**[PR #21](https://github.com/geral-qempire/terraform-modules/pull/21)** - feat: GenAI Azure modules for AI Hub pattern
- feat: add GenAI Azure modules for AI Hub pattern<br><br>Replace legacy modules with a new set of modules for Azure GenAI<br>projects using the ML Workspace Hub architecture:<br><br>- az_ai_hub: ML Workspace (kind=Hub) with managed network isolation<br>- az_ai_project: ML Workspace Project via azapi (separate RG)<br>- az_ai_connection: workspace connections with AAD/RBAC auth (no keys)<br>- az_ai_outbound_rules: bulk FQDN + sequential PE outbound rules<br>- az_storage_account: rewritten with network rules and identity<br>- az_key_vault: RBAC authorization, no access policies<br>- az_ai_search: AI Search with configurable replicas and RBAC<br>- az_sql_database: MSSQL server + database with AAD-only admin<br><br>Removed: az_action_group_map, az_name_generator, az_private_endpoint,<br>az_rbac_profile_assignment (superseded by new architecture).<br><br>Co-authored-by: Cursor <cursoragent@cursor.com>