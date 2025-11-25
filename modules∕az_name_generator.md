# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "modules_az_name_generator" {
  source = "git::https://github.com/geral-qempire/terraform-modules.git?ref=modules/az_name_generator/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.12.1 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_random"></a> [random](#provider\_random) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [random_string.postfix](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/string) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_environment"></a> [environment](#input\_environment) | The environment (e.g., dev, qua, prd) | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | The full location name (e.g., North Europe, northeurope). Will be mapped to abbreviation. | `string` | n/a | yes |
| <a name="input_project_name"></a> [project\_name](#input\_project\_name) | The project name (e.g., cipo) | `string` | n/a | yes |
| <a name="input_resource_type"></a> [resource\_type](#input\_resource\_type) | The resource type abbreviation (e.g., rg, st, vnet) | `string` | n/a | yes |
| <a name="input_merged"></a> [merged](#input\_merged) | Whether to merge all parts together without separators (no hyphens) | `bool` | `false` | no |
| <a name="input_org_code"></a> [org\_code](#input\_org\_code) | Optional organization code to include in the name (e.g., bdso) | `string` | `null` | no |
| <a name="input_random_postfix"></a> [random\_postfix](#input\_random\_postfix) | Whether to append a random 4-character postfix to the name | `bool` | `false` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_location_abbreviation"></a> [location\_abbreviation](#output\_location\_abbreviation) | The abbreviation for the location |
| <a name="output_name"></a> [name](#output\_name) | The generated name following the naming convention |
| <a name="output_resource_abbreviation"></a> [resource\_abbreviation](#output\_resource\_abbreviation) | The abbreviation for the resource type |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2025-11-25)

- :twisted_rightwards_arrows:**[PR #12](https://github.com/geral-qempire/terraform-modules/pull/12)** - feature: add new base modules