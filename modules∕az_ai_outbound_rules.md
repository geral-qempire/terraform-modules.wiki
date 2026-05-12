# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "modules_az_ai_outbound_rules" {
  source = "git::https://github.com/geral-qempire/terraform-modules.git?ref=modules/az_ai_outbound_rules/v1.0.0"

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
| [azapi_resource.pe_rules](https://registry.terraform.io/providers/Azure/azapi/latest/docs/resources/resource) | resource |
| [azapi_update_resource.fqdn_rules](https://registry.terraform.io/providers/Azure/azapi/latest/docs/resources/update_resource) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_workspace_id"></a> [workspace\_id](#input\_workspace\_id) | Resource ID of the AI Hub workspace to add outbound rules to. | `string` | n/a | yes |
| <a name="input_fqdn_rules"></a> [fqdn\_rules](#input\_fqdn\_rules) | List of FQDN destinations to allow through the managed network firewall. | `list(string)` | `[]` | no |
| <a name="input_private_endpoint_rules"></a> [private\_endpoint\_rules](#input\_private\_endpoint\_rules) | Map of private endpoint outbound rules. Key is the rule name. | <pre>map(object({<br/>    service_resource_id = string<br/>    subresource_target  = string<br/>    spark_enabled       = optional(bool, false)<br/>  }))</pre> | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_fqdn_rule_names"></a> [fqdn\_rule\_names](#output\_fqdn\_rule\_names) | Names of the FQDN outbound rules created. |
| <a name="output_pe_rule_ids"></a> [pe\_rule\_ids](#output\_pe\_rule\_ids) | Resource IDs of the private endpoint outbound rules. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-05-12)

- :twisted_rightwards_arrows:**[PR #21](https://github.com/geral-qempire/terraform-modules/pull/21)** - feat: GenAI Azure modules for AI Hub pattern
- feat: add GenAI Azure modules for AI Hub pattern<br><br>Replace legacy modules with a new set of modules for Azure GenAI<br>projects using the ML Workspace Hub architecture:<br><br>- az_ai_hub: ML Workspace (kind=Hub) with managed network isolation<br>- az_ai_project: ML Workspace Project via azapi (separate RG)<br>- az_ai_connection: workspace connections with AAD/RBAC auth (no keys)<br>- az_ai_outbound_rules: bulk FQDN + sequential PE outbound rules<br>- az_storage_account: rewritten with network rules and identity<br>- az_key_vault: RBAC authorization, no access policies<br>- az_ai_search: AI Search with configurable replicas and RBAC<br>- az_sql_database: MSSQL server + database with AAD-only admin<br><br>Removed: az_action_group_map, az_name_generator, az_private_endpoint,<br>az_rbac_profile_assignment (superseded by new architecture).<br><br>Co-authored-by: Cursor <cursoragent@cursor.com>