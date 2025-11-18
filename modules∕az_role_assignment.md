# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "modules_az_role_assignment" {
  source = "git::https://github.com/geral-qempire/terraform-modules.git?ref=modules/az_role_assignment/v1.0.0"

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
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [azurerm_role_assignment.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_rbac"></a> [rbac](#input\_rbac) | Map of RBAC bindings keyed by a stable id | <pre>map(object({<br/>    principal_id         = string<br/>    scope                = optional(string)<br/>    role_definition_id   = optional(string)<br/>    role_definition_name = optional(string)<br/>    principal_type       = optional(string)<br/>  }))</pre> | n/a | yes |
| <a name="input_skip_service_principal_aad_check"></a> [skip\_service\_principal\_aad\_check](#input\_skip\_service\_principal\_aad\_check) | n/a | `bool` | `true` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_role_assignment_ids"></a> [role\_assignment\_ids](#output\_role\_assignment\_ids) | Map of role assignment resource IDs keyed by the RBAC map key |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2025-11-18)

- :twisted_rightwards_arrows:**[PR #8](https://github.com/geral-qempire/terraform-modules/pull/8)** - Initial commit: Add first modules