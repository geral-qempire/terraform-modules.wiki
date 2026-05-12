# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "modules_az_key_vault" {
  source = "git::https://github.com/geral-qempire/terraform-modules.git?ref=modules/az_key_vault/v1.0.0"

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
| [azurerm_key_vault.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/key_vault) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_location"></a> [location](#input\_location) | Azure region for the key vault. | `string` | n/a | yes |
| <a name="input_name"></a> [name](#input\_name) | Name of the key vault. Must be globally unique, 3-24 chars. | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Name of the resource group. | `string` | n/a | yes |
| <a name="input_tenant_id"></a> [tenant\_id](#input\_tenant\_id) | Azure AD tenant ID for the key vault. | `string` | n/a | yes |
| <a name="input_network_bypass"></a> [network\_bypass](#input\_network\_bypass) | Services that bypass network rules. | `string` | `"AzureServices"` | no |
| <a name="input_network_default_action"></a> [network\_default\_action](#input\_network\_default\_action) | Default action when no network rule matches. | `string` | `"Deny"` | no |
| <a name="input_network_ip_rules"></a> [network\_ip\_rules](#input\_network\_ip\_rules) | List of IP addresses or CIDR ranges to allow. | `list(string)` | `[]` | no |
| <a name="input_public_network_access_enabled"></a> [public\_network\_access\_enabled](#input\_public\_network\_access\_enabled) | Whether public network access is allowed. | `bool` | `true` | no |
| <a name="input_purge_protection_enabled"></a> [purge\_protection\_enabled](#input\_purge\_protection\_enabled) | Enable purge protection to prevent permanent deletion during retention period. | `bool` | `false` | no |
| <a name="input_sku_name"></a> [sku\_name](#input\_sku\_name) | SKU name for the key vault (standard or premium). | `string` | `"standard"` | no |
| <a name="input_soft_delete_retention_days"></a> [soft\_delete\_retention\_days](#input\_soft\_delete\_retention\_days) | Number of days to retain soft-deleted items. | `number` | `90` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags to apply to the key vault. | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_id"></a> [id](#output\_id) | Resource ID of the key vault. |
| <a name="output_name"></a> [name](#output\_name) | Name of the key vault. |
| <a name="output_vault_uri"></a> [vault\_uri](#output\_vault\_uri) | URI of the key vault. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-05-12)

- :twisted_rightwards_arrows:**[PR #21](https://github.com/geral-qempire/terraform-modules/pull/21)** - feat: GenAI Azure modules for AI Hub pattern
- feat: add GenAI Azure modules for AI Hub pattern<br><br>Replace legacy modules with a new set of modules for Azure GenAI<br>projects using the ML Workspace Hub architecture:<br><br>- az_ai_hub: ML Workspace (kind=Hub) with managed network isolation<br>- az_ai_project: ML Workspace Project via azapi (separate RG)<br>- az_ai_connection: workspace connections with AAD/RBAC auth (no keys)<br>- az_ai_outbound_rules: bulk FQDN + sequential PE outbound rules<br>- az_storage_account: rewritten with network rules and identity<br>- az_key_vault: RBAC authorization, no access policies<br>- az_ai_search: AI Search with configurable replicas and RBAC<br>- az_sql_database: MSSQL server + database with AAD-only admin<br><br>Removed: az_action_group_map, az_name_generator, az_private_endpoint,<br>az_rbac_profile_assignment (superseded by new architecture).<br><br>Co-authored-by: Cursor <cursoragent@cursor.com>