# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "modules_az_ai_connection" {
  source = "git::https://github.com/geral-qempire/terraform-modules.git?ref=modules/az_ai_connection/v1.0.0"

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
| <a name="input_category"></a> [category](#input\_category) | Connection category. | `string` | n/a | yes |
| <a name="input_name"></a> [name](#input\_name) | Name of the workspace connection. | `string` | n/a | yes |
| <a name="input_target"></a> [target](#input\_target) | Target endpoint URL or resource ID for the connection. | `string` | n/a | yes |
| <a name="input_workspace_id"></a> [workspace\_id](#input\_workspace\_id) | Resource ID of the parent AI Hub or Project workspace. | `string` | n/a | yes |
| <a name="input_is_shared_to_all"></a> [is\_shared\_to\_all](#input\_is\_shared\_to\_all) | Whether this connection is shared to all projects under the hub. | `bool` | `true` | no |
| <a name="input_metadata"></a> [metadata](#input\_metadata) | Optional metadata key-value pairs for the connection. | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_id"></a> [id](#output\_id) | Resource ID of the workspace connection. |
| <a name="output_name"></a> [name](#output\_name) | Name of the workspace connection. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-05-12)

- :twisted_rightwards_arrows:**[PR #21](https://github.com/geral-qempire/terraform-modules/pull/21)** - feat: GenAI Azure modules for AI Hub pattern
- feat: add GenAI Azure modules for AI Hub pattern<br><br>Replace legacy modules with a new set of modules for Azure GenAI<br>projects using the ML Workspace Hub architecture:<br><br>- az_ai_hub: ML Workspace (kind=Hub) with managed network isolation<br>- az_ai_project: ML Workspace Project via azapi (separate RG)<br>- az_ai_connection: workspace connections with AAD/RBAC auth (no keys)<br>- az_ai_outbound_rules: bulk FQDN + sequential PE outbound rules<br>- az_storage_account: rewritten with network rules and identity<br>- az_key_vault: RBAC authorization, no access policies<br>- az_ai_search: AI Search with configurable replicas and RBAC<br>- az_sql_database: MSSQL server + database with AAD-only admin<br><br>Removed: az_action_group_map, az_name_generator, az_private_endpoint,<br>az_rbac_profile_assignment (superseded by new architecture).<br><br>Co-authored-by: Cursor <cursoragent@cursor.com>