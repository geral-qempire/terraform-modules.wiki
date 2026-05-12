# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "modules_az_ai_project" {
  source = "git::https://github.com/geral-qempire/terraform-modules.git?ref=modules/az_ai_project/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.6 |
| <a name="requirement_azapi"></a> [azapi](#requirement\_azapi) | >= 2.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azapi"></a> [azapi](#provider\_azapi) | >= 2.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [azapi_resource.this](https://registry.terraform.io/providers/Azure/azapi/latest/docs/resources/resource) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_hub_workspace_id"></a> [hub\_workspace\_id](#input\_hub\_workspace\_id) | Resource ID of the parent AI Hub workspace. | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure region for the AI Project. | `string` | n/a | yes |
| <a name="input_name"></a> [name](#input\_name) | Name of the AI Project workspace. | `string` | n/a | yes |
| <a name="input_resource_group_id"></a> [resource\_group\_id](#input\_resource\_group\_id) | Resource ID of the resource group where the project is deployed (can differ from hub RG). | `string` | n/a | yes |
| <a name="input_description"></a> [description](#input\_description) | Description of the AI Project. | `string` | `""` | no |
| <a name="input_friendly_name"></a> [friendly\_name](#input\_friendly\_name) | Friendly display name of the AI Project. | `string` | `""` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags to apply to the AI Project. | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_id"></a> [id](#output\_id) | Resource ID of the AI Project workspace. |
| <a name="output_name"></a> [name](#output\_name) | Name of the AI Project workspace. |
| <a name="output_principal_id"></a> [principal\_id](#output\_principal\_id) | Principal ID of the system-assigned managed identity. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-05-12)

- :twisted_rightwards_arrows:**[PR #21](https://github.com/geral-qempire/terraform-modules/pull/21)** - feat: GenAI Azure modules for AI Hub pattern
- feat: add GenAI Azure modules for AI Hub pattern<br><br>Replace legacy modules with a new set of modules for Azure GenAI<br>projects using the ML Workspace Hub architecture:<br><br>- az_ai_hub: ML Workspace (kind=Hub) with managed network isolation<br>- az_ai_project: ML Workspace Project via azapi (separate RG)<br>- az_ai_connection: workspace connections with AAD/RBAC auth (no keys)<br>- az_ai_outbound_rules: bulk FQDN + sequential PE outbound rules<br>- az_storage_account: rewritten with network rules and identity<br>- az_key_vault: RBAC authorization, no access policies<br>- az_ai_search: AI Search with configurable replicas and RBAC<br>- az_sql_database: MSSQL server + database with AAD-only admin<br><br>Removed: az_action_group_map, az_name_generator, az_private_endpoint,<br>az_rbac_profile_assignment (superseded by new architecture).<br><br>Co-authored-by: Cursor <cursoragent@cursor.com>