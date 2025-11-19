# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "modules_az_storage_account_v2" {
  source = "git::https://github.com/geral-qempire/terraform-modules.git?ref=modules/az_storage_account_v2/v1.1.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_azapi"></a> [azapi](#requirement\_azapi) | >= 1.13.1 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | >= 4.38.1 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azapi"></a> [azapi](#provider\_azapi) | >= 1.13.1 |
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | >= 4.38.1 |
| <a name="provider_azurerm.dns"></a> [azurerm.dns](#provider\_azurerm.dns) | >= 4.38.1 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [azapi_update_resource.geo_priority_replication](https://registry.terraform.io/providers/azure/azapi/latest/docs/resources/update_resource) | resource |
| [azurerm_monitor_metric_alert.availability](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/monitor_metric_alert) | resource |
| [azurerm_monitor_metric_alert.success_server_latency](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/monitor_metric_alert) | resource |
| [azurerm_monitor_metric_alert.used_capacity](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/monitor_metric_alert) | resource |
| [azurerm_private_endpoint.blob](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_endpoint) | resource |
| [azurerm_private_endpoint.dfs](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_endpoint) | resource |
| [azurerm_private_endpoint.file](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_endpoint) | resource |
| [azurerm_private_endpoint.queue](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_endpoint) | resource |
| [azurerm_private_endpoint.table](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_endpoint) | resource |
| [azurerm_storage_account.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/storage_account) | resource |
| [azurerm_private_dns_zone.blob](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/private_dns_zone) | data source |
| [azurerm_private_dns_zone.dfs](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/private_dns_zone) | data source |
| [azurerm_private_dns_zone.file](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/private_dns_zone) | data source |
| [azurerm_private_dns_zone.queue](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/private_dns_zone) | data source |
| [azurerm_private_dns_zone.table](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/private_dns_zone) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_environment"></a> [environment](#input\_environment) | Environment project (dev, qua or prd) | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Specifies the supported Azure location where the resource exists. | `string` | n/a | yes |
| <a name="input_region_abbreviations"></a> [region\_abbreviations](#input\_region\_abbreviations) | Map of Azure locations to abbreviations. | `map(string)` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | The name of the Resource Group where the Storage Account should exist. | `string` | n/a | yes |
| <a name="input_service_prefix"></a> [service\_prefix](#input\_service\_prefix) | Prefix or name of the project | `string` | n/a | yes |
| <a name="input_access_tier"></a> [access\_tier](#input\_access\_tier) | Defines the access tier for BlobStorage and StorageV2 accounts. Possible values are Hot and Cool. | `string` | `"Hot"` | no |
| <a name="input_account_kind"></a> [account\_kind](#input\_account\_kind) | Defines the Kind of account. Possible values are Storage, StorageV2 and BlobStorage. | `string` | `"StorageV2"` | no |
| <a name="input_account_replication_type"></a> [account\_replication\_type](#input\_account\_replication\_type) | The type of replication to use for this storage account. Possible values include LRS, GRS, RAGRS, ZRS, GZRS and RAGZRS. | `string` | `"LRS"` | no |
| <a name="input_account_tier"></a> [account\_tier](#input\_account\_tier) | The Tier to use for this storage account. Possible values are Standard and Premium. | `string` | `"Standard"` | no |
| <a name="input_availability_alert_action_group_ids"></a> [availability\_alert\_action\_group\_ids](#input\_availability\_alert\_action\_group\_ids) | Action Group IDs to notify for the availability alert. | `list(string)` | `[]` | no |
| <a name="input_availability_alert_aggregation"></a> [availability\_alert\_aggregation](#input\_availability\_alert\_aggregation) | Aggregation for the availability alert criteria. | `string` | `"Average"` | no |
| <a name="input_availability_alert_auto_mitigate"></a> [availability\_alert\_auto\_mitigate](#input\_availability\_alert\_auto\_mitigate) | Whether the availability alert should auto mitigate when conditions clear. | `bool` | `true` | no |
| <a name="input_availability_alert_description"></a> [availability\_alert\_description](#input\_availability\_alert\_description) | Optional description for the availability alert. Auto-generated if not provided. | `string` | `null` | no |
| <a name="input_availability_alert_enabled"></a> [availability\_alert\_enabled](#input\_availability\_alert\_enabled) | Whether the availability alert is enabled. | `bool` | `true` | no |
| <a name="input_availability_alert_frequency"></a> [availability\_alert\_frequency](#input\_availability\_alert\_frequency) | Evaluation frequency for the availability alert. Default PT1M. | `string` | `"PT1M"` | no |
| <a name="input_availability_alert_name"></a> [availability\_alert\_name](#input\_availability\_alert\_name) | Optional custom name for the availability alert. Defaults to alrt-avail-<resource-name>. | `string` | `null` | no |
| <a name="input_availability_alert_operator"></a> [availability\_alert\_operator](#input\_availability\_alert\_operator) | Operator for the availability alert criteria. | `string` | `"LessThan"` | no |
| <a name="input_availability_alert_severity"></a> [availability\_alert\_severity](#input\_availability\_alert\_severity) | Alert severity (0-4). Default is 1. | `number` | `1` | no |
| <a name="input_availability_alert_threshold"></a> [availability\_alert\_threshold](#input\_availability\_alert\_threshold) | Availability threshold percentage. Alert fires when below this value. | `number` | `100` | no |
| <a name="input_availability_alert_window_size"></a> [availability\_alert\_window\_size](#input\_availability\_alert\_window\_size) | Time window for the availability alert. Default PT1M. | `string` | `"PT1M"` | no |
| <a name="input_blob_delete_retention_days"></a> [blob\_delete\_retention\_days](#input\_blob\_delete\_retention\_days) | Retention (in days) for blob soft delete. Omit to leave unset. | `number` | `null` | no |
| <a name="input_blob_last_access_time_enabled"></a> [blob\_last\_access\_time\_enabled](#input\_blob\_last\_access\_time\_enabled) | Enable last access time tracking for blob service. | `bool` | `false` | no |
| <a name="input_blob_versioning_enabled"></a> [blob\_versioning\_enabled](#input\_blob\_versioning\_enabled) | Enable blob versioning on the storage account. | `bool` | `false` | no |
| <a name="input_container_delete_retention_days"></a> [container\_delete\_retention\_days](#input\_container\_delete\_retention\_days) | Retention (in days) for container soft delete. Omit to leave unset. | `number` | `null` | no |
| <a name="input_dns_resource_group_name"></a> [dns\_resource\_group\_name](#input\_dns\_resource\_group\_name) | Resource Group name containing the Private DNS Zones for storage endpoints. | `string` | `""` | no |
| <a name="input_enable_availability_alert"></a> [enable\_availability\_alert](#input\_enable\_availability\_alert) | Enable the availability metric alert. | `bool` | `true` | no |
| <a name="input_enable_geo_priority_replication"></a> [enable\_geo\_priority\_replication](#input\_enable\_geo\_priority\_replication) | Enables Geo Priority Replication for blob storage via AzAPI. | `bool` | `false` | no |
| <a name="input_enable_private_endpoint_blob"></a> [enable\_private\_endpoint\_blob](#input\_enable\_private\_endpoint\_blob) | Create a private endpoint for blob service. | `bool` | `true` | no |
| <a name="input_enable_private_endpoint_dfs"></a> [enable\_private\_endpoint\_dfs](#input\_enable\_private\_endpoint\_dfs) | Create a private endpoint for dfs (Data Lake Gen2) service. | `bool` | `false` | no |
| <a name="input_enable_private_endpoint_file"></a> [enable\_private\_endpoint\_file](#input\_enable\_private\_endpoint\_file) | Create a private endpoint for file service. | `bool` | `false` | no |
| <a name="input_enable_private_endpoint_queue"></a> [enable\_private\_endpoint\_queue](#input\_enable\_private\_endpoint\_queue) | Create a private endpoint for queue service. | `bool` | `false` | no |
| <a name="input_enable_private_endpoint_table"></a> [enable\_private\_endpoint\_table](#input\_enable\_private\_endpoint\_table) | Create a private endpoint for table service. | `bool` | `false` | no |
| <a name="input_enable_success_server_latency_alert"></a> [enable\_success\_server\_latency\_alert](#input\_enable\_success\_server\_latency\_alert) | Enable the success server latency metric alert. | `bool` | `true` | no |
| <a name="input_enable_used_capacity_alert"></a> [enable\_used\_capacity\_alert](#input\_enable\_used\_capacity\_alert) | Enable the used capacity metric alert. | `bool` | `true` | no |
| <a name="input_identity"></a> [identity](#input\_identity) | Managed identity configuration. Possible types: SystemAssigned, UserAssigned, or SystemAssigned, UserAssigned. | <pre>object({<br/>    type         = string<br/>    identity_ids = optional(list(string), [])<br/>  })</pre> | <pre>{<br/>  "type": "SystemAssigned"<br/>}</pre> | no |
| <a name="input_infrastructure_encryption_enabled"></a> [infrastructure\_encryption\_enabled](#input\_infrastructure\_encryption\_enabled) | Enables infrastructure encryption. | `bool` | `false` | no |
| <a name="input_min_tls_version"></a> [min\_tls\_version](#input\_min\_tls\_version) | The minimum supported TLS version for the storage account. | `string` | `"TLS1_2"` | no |
| <a name="input_network_rules_bypass"></a> [network\_rules\_bypass](#input\_network\_rules\_bypass) | List of services which bypass the network rules. Common values include AzureServices, Logging, Metrics, None. | `list(string)` | <pre>[<br/>  "AzureServices"<br/>]</pre> | no |
| <a name="input_network_rules_default_action"></a> [network\_rules\_default\_action](#input\_network\_rules\_default\_action) | The default action for network rules. Possible values are Allow or Deny. | `string` | `"Deny"` | no |
| <a name="input_private_endpoint_location"></a> [private\_endpoint\_location](#input\_private\_endpoint\_location) | Location to deploy Private Endpoints. If empty, falls back to module location. | `string` | `""` | no |
| <a name="input_public_network_access_enabled"></a> [public\_network\_access\_enabled](#input\_public\_network\_access\_enabled) | Specifies whether Public Network Access is allowed for this resource. | `bool` | `false` | no |
| <a name="input_shared_access_key_enabled"></a> [shared\_access\_key\_enabled](#input\_shared\_access\_key\_enabled) | Specifies whether the storage account permits Shared Key access. | `bool` | `true` | no |
| <a name="input_subnet_id"></a> [subnet\_id](#input\_subnet\_id) | Subnet ID where private endpoints will be deployed. | `string` | `""` | no |
| <a name="input_success_server_latency_alert_action_group_ids"></a> [success\_server\_latency\_alert\_action\_group\_ids](#input\_success\_server\_latency\_alert\_action\_group\_ids) | Action Group IDs to notify for the success server latency alert. | `list(string)` | `[]` | no |
| <a name="input_success_server_latency_alert_aggregation"></a> [success\_server\_latency\_alert\_aggregation](#input\_success\_server\_latency\_alert\_aggregation) | Aggregation for the success server latency alert criteria. | `string` | `"Average"` | no |
| <a name="input_success_server_latency_alert_auto_mitigate"></a> [success\_server\_latency\_alert\_auto\_mitigate](#input\_success\_server\_latency\_alert\_auto\_mitigate) | Whether the success server latency alert should auto mitigate when conditions clear. | `bool` | `true` | no |
| <a name="input_success_server_latency_alert_description"></a> [success\_server\_latency\_alert\_description](#input\_success\_server\_latency\_alert\_description) | Optional description for the success server latency alert. Auto-generated if not provided. | `string` | `null` | no |
| <a name="input_success_server_latency_alert_enabled"></a> [success\_server\_latency\_alert\_enabled](#input\_success\_server\_latency\_alert\_enabled) | Whether the success server latency alert is enabled. | `bool` | `true` | no |
| <a name="input_success_server_latency_alert_frequency"></a> [success\_server\_latency\_alert\_frequency](#input\_success\_server\_latency\_alert\_frequency) | Evaluation frequency for the success server latency alert. Default PT1M. | `string` | `"PT1M"` | no |
| <a name="input_success_server_latency_alert_name"></a> [success\_server\_latency\_alert\_name](#input\_success\_server\_latency\_alert\_name) | Optional custom name for the success server latency alert. Defaults to alrt-sslat-<resource-name>. | `string` | `null` | no |
| <a name="input_success_server_latency_alert_operator"></a> [success\_server\_latency\_alert\_operator](#input\_success\_server\_latency\_alert\_operator) | Operator for the success server latency alert criteria. | `string` | `"GreaterThan"` | no |
| <a name="input_success_server_latency_alert_severity"></a> [success\_server\_latency\_alert\_severity](#input\_success\_server\_latency\_alert\_severity) | Alert severity (0-4). Default is 2. | `number` | `2` | no |
| <a name="input_success_server_latency_alert_threshold"></a> [success\_server\_latency\_alert\_threshold](#input\_success\_server\_latency\_alert\_threshold) | Latency threshold in milliseconds. Alert fires when above this value. | `number` | `1000` | no |
| <a name="input_success_server_latency_alert_window_size"></a> [success\_server\_latency\_alert\_window\_size](#input\_success\_server\_latency\_alert\_window\_size) | Time window for the success server latency alert. Default PT5M. | `string` | `"PT5M"` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Optional tags to add to resources. | `map(string)` | `{}` | no |
| <a name="input_used_capacity_alert_action_group_ids"></a> [used\_capacity\_alert\_action\_group\_ids](#input\_used\_capacity\_alert\_action\_group\_ids) | Action Group IDs to notify for the used capacity alert. | `list(string)` | `[]` | no |
| <a name="input_used_capacity_alert_aggregation"></a> [used\_capacity\_alert\_aggregation](#input\_used\_capacity\_alert\_aggregation) | Aggregation for the used capacity alert criteria. | `string` | `"Average"` | no |
| <a name="input_used_capacity_alert_auto_mitigate"></a> [used\_capacity\_alert\_auto\_mitigate](#input\_used\_capacity\_alert\_auto\_mitigate) | Whether the used capacity alert should auto mitigate when conditions clear. | `bool` | `true` | no |
| <a name="input_used_capacity_alert_description"></a> [used\_capacity\_alert\_description](#input\_used\_capacity\_alert\_description) | Optional description for the used capacity alert. Auto-generated if not provided. | `string` | `null` | no |
| <a name="input_used_capacity_alert_enabled"></a> [used\_capacity\_alert\_enabled](#input\_used\_capacity\_alert\_enabled) | Whether the used capacity alert is enabled. | `bool` | `true` | no |
| <a name="input_used_capacity_alert_frequency"></a> [used\_capacity\_alert\_frequency](#input\_used\_capacity\_alert\_frequency) | Evaluation frequency for the used capacity alert. Default PT1H. | `string` | `"PT1H"` | no |
| <a name="input_used_capacity_alert_name"></a> [used\_capacity\_alert\_name](#input\_used\_capacity\_alert\_name) | Optional custom name for the used capacity alert. Defaults to alrt-used-<resource-name>. | `string` | `null` | no |
| <a name="input_used_capacity_alert_operator"></a> [used\_capacity\_alert\_operator](#input\_used\_capacity\_alert\_operator) | Operator for the used capacity alert criteria. | `string` | `"GreaterThan"` | no |
| <a name="input_used_capacity_alert_severity"></a> [used\_capacity\_alert\_severity](#input\_used\_capacity\_alert\_severity) | Alert severity (0-4). Default is 3. | `number` | `3` | no |
| <a name="input_used_capacity_alert_threshold"></a> [used\_capacity\_alert\_threshold](#input\_used\_capacity\_alert\_threshold) | Used capacity threshold in bytes. Alert fires when above this value. | `number` | `500000000000000` | no |
| <a name="input_used_capacity_alert_window_size"></a> [used\_capacity\_alert\_window\_size](#input\_used\_capacity\_alert\_window\_size) | Time window for the used capacity alert. Default PT1H. | `string` | `"PT1H"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_availability_alert_id"></a> [availability\_alert\_id](#output\_availability\_alert\_id) | Resource ID of the availability metric alert (null if disabled). |
| <a name="output_availability_alert_name"></a> [availability\_alert\_name](#output\_availability\_alert\_name) | Name of the availability metric alert (null if disabled). |
| <a name="output_private_endpoint_blob_id"></a> [private\_endpoint\_blob\_id](#output\_private\_endpoint\_blob\_id) | The ID of the Blob private endpoint if created, otherwise null. |
| <a name="output_private_endpoint_file_id"></a> [private\_endpoint\_file\_id](#output\_private\_endpoint\_file\_id) | The ID of the File private endpoint if created, otherwise null. |
| <a name="output_storage_account_id"></a> [storage\_account\_id](#output\_storage\_account\_id) | The ID of the Storage Account. |
| <a name="output_storage_account_name"></a> [storage\_account\_name](#output\_storage\_account\_name) | The Name of the Storage Account. |
| <a name="output_storage_account_primary_access_key"></a> [storage\_account\_primary\_access\_key](#output\_storage\_account\_primary\_access\_key) | Primary access key for the Storage Account. |
| <a name="output_storage_account_primary_blob_endpoint"></a> [storage\_account\_primary\_blob\_endpoint](#output\_storage\_account\_primary\_blob\_endpoint) | Primary Blob service endpoint for the Storage Account. |
| <a name="output_success_server_latency_alert_id"></a> [success\_server\_latency\_alert\_id](#output\_success\_server\_latency\_alert\_id) | Resource ID of the success server latency metric alert (null if disabled). |
| <a name="output_success_server_latency_alert_name"></a> [success\_server\_latency\_alert\_name](#output\_success\_server\_latency\_alert\_name) | Name of the success server latency metric alert (null if disabled). |
| <a name="output_used_capacity_alert_id"></a> [used\_capacity\_alert\_id](#output\_used\_capacity\_alert\_id) | Resource ID of the used capacity metric alert (null if disabled). |
| <a name="output_used_capacity_alert_name"></a> [used\_capacity\_alert\_name](#output\_used\_capacity\_alert\_name) | Name of the used capacity metric alert (null if disabled). |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.1` (2025-11-19)

- :twisted_rightwards_arrows:**[PR #11](https://github.com/geral-qempire/terraform-modules/pull/11)** - chore: update the storage account api version

## `v1.1.0` (2025-11-19)

- :twisted_rightwards_arrows:**[PR #10](https://github.com/geral-qempire/terraform-modules/pull/10)** - feature(az_storage_account_v2): Add geo replication flag

## `v1.0.1` (2025-11-18)

- :twisted_rightwards_arrows:**[PR #9](https://github.com/geral-qempire/terraform-modules/pull/9)** - fix(az_rbac_profile_assignment): Fix module reference

## `v1.0.0` (2025-11-18)

- :twisted_rightwards_arrows:**[PR #8](https://github.com/geral-qempire/terraform-modules/pull/8)** - Initial commit: Add first modules