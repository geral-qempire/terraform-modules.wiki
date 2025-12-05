# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "modules_az_action_group_map_tests" {
  source = "git::https://github.com/geral-qempire/terraform-modules.git?ref=modules/az_action_group_map/tests/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | ~> 1.10.7 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | ~> 4.38 |

## Providers

No providers.

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_action_group"></a> [action\_group](#module\_action\_group) | ../ | n/a |

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_email_receivers"></a> [email\_receivers](#input\_email\_receivers) | Map of email receivers to add to the action group, keyed by receiver name. | <pre>map(object({<br/>    email_address = string<br/>  }))</pre> | n/a | yes |
| <a name="input_infra_subscription_id"></a> [infra\_subscription\_id](#input\_infra\_subscription\_id) | Azure subscription ID for the infrastructure. | `string` | n/a | yes |
| <a name="input_name"></a> [name](#input\_name) | Name of the action group. | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Resource group in which to create the action group. | `string` | n/a | yes |
| <a name="input_enabled"></a> [enabled](#input\_enabled) | Whether the action group is enabled. | `bool` | `true` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags applied to the action group. | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_action_group_id"></a> [action\_group\_id](#output\_action\_group\_id) | Resource ID of the action group. |
| <a name="output_action_group_name"></a> [action\_group\_name](#output\_action\_group\_name) | Name of the action group. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2025-12-05)

- :twisted_rightwards_arrows:**[PR #16](https://github.com/geral-qempire/terraform-modules/pull/16)** - Dev
- Add tests
- Update versions