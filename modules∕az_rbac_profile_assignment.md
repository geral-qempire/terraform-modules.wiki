# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "modules_az_rbac_profile_assignment" {
  source = "git::https://github.com/geral-qempire/terraform-modules.git?ref=modules/az_rbac_profile_assignment/v1.1.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azuread"></a> [azuread](#provider\_azuread) | n/a |
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [azurerm_role_assignment.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azuread_group.groups](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/data-sources/group) | data source |
| [azuread_service_principal.service_principals](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/data-sources/service_principal) | data source |
| [azuread_user.users](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/data-sources/user) | data source |
| [azurerm_user_assigned_identity.managed_identities](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/user_assigned_identity) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_roles"></a> [roles](#input\_roles) | List of role definition names to assign (e.g., 'Storage Blob Data Contributor') | `list(string)` | n/a | yes |
| <a name="input_principals"></a> [principals](#input\_principals) | List of principal objects with name and type. Each principal object should have:<br/>- `name` (string): Display name for Users/Groups/ServicePrincipals, or resource ID for Managed Identities<br/>- `type` (string): Principal type - "User", "Group", "ServicePrincipal", or "ManagedIdentity" | <pre>list(object({<br/>    name = string<br/>    type = string<br/>  }))</pre> | `[]` | no |
| <a name="input_scope"></a> [scope](#input\_scope) | The Azure resource ID where roles will be assigned | `string` | `null` | no |
| <a name="input_scopes"></a> [scopes](#input\_scopes) | List of Azure resource IDs where roles will be assigned | `list(string)` | `[]` | no |
| <a name="input_skip_service_principal_aad_check"></a> [skip\_service\_principal\_aad\_check](#input\_skip\_service\_principal\_aad\_check) | If set to true, skips the Azure Active Directory check for the service principal in the tenant | `bool` | `true` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_role_assignment_ids"></a> [role\_assignment\_ids](#output\_role\_assignment\_ids) | Map of role assignment resource IDs keyed by the assignment key |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.0` (2025-11-25)

- :twisted_rightwards_arrows:**[PR #12](https://github.com/geral-qempire/terraform-modules/pull/12)** - feature: add new base modules

## `v1.0.1` (2025-11-18)

- :twisted_rightwards_arrows:**[PR #9](https://github.com/geral-qempire/terraform-modules/pull/9)** - fix(az_rbac_profile_assignment): Fix module reference

## `v1.0.0` (2025-11-18)

- :twisted_rightwards_arrows:**[PR #8](https://github.com/geral-qempire/terraform-modules/pull/8)** - Initial commit: Add first modules