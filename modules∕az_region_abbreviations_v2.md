# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "modules_az_region_abbreviations_v2" {
  source = "git::https://github.com/geral-qempire/terraform-modules.git?ref=modules/az_region_abbreviations_v2/v1.0.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.12.1 |
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.12.1 |

## Providers

No providers.

## Modules

No modules.

## Resources

No resources.

## Inputs

No inputs.

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_regions"></a> [regions](#output\_regions) | Map of Azure location names to abbreviations |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.1` (2025-11-18)

- :twisted_rightwards_arrows:**[PR #9](https://github.com/geral-qempire/terraform-modules/pull/9)** - fix(az_rbac_profile_assignment): Fix module reference

## `v1.0.0` (2025-11-18)

- :twisted_rightwards_arrows:**[PR #8](https://github.com/geral-qempire/terraform-modules/pull/8)** - Initial commit: Add first modules