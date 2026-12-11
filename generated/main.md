<!--
Replace this comment with an introduction about the module!
Text and markdown up here will be preserved over time,
while the rest of the wiki page is generated from the release process.
-->

<!-- WARNING: Sections below this comment will be replaced and/or added to automatically. -->

<!-- BEGIN DOCS -->
# Module Location
To use this module in your Terraform, use the below source value.

```hcl
module "main" {
  source = "git@github.com:miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration?ref=1.12.0"

  # also any inputs for the module (see below)
}
```

# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.7, < 2.0 |
| <a name="requirement_azapi"></a> [azapi](#requirement\_azapi) | ~> 2.0 |
| <a name="requirement_azuread"></a> [azuread](#requirement\_azuread) | ~> 3.0 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | >= 4.0, < 6.0 |
| <a name="requirement_random"></a> [random](#requirement\_random) | ~> 3.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azapi"></a> [azapi](#provider\_azapi) | 2.9.0 |
| <a name="provider_azuread"></a> [azuread](#provider\_azuread) | 3.8.0 |
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | 4.71.0 |
| <a name="provider_random"></a> [random](#provider\_random) | 3.8.1 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_fslogix"></a> [fslogix](#module\_fslogix) | miljodir/storage-account/azurerm | ~> 1.12 |

## Resources

| Name | Type |
|------|------|
| [azapi_resource.avd_host_config](https://registry.terraform.io/providers/azure/azapi/latest/docs/resources/resource) | resource |
| [azapi_resource.avd_host_management](https://registry.terraform.io/providers/azure/azapi/latest/docs/resources/resource) | resource |
| [azapi_resource.avd_host_pool](https://registry.terraform.io/providers/azure/azapi/latest/docs/resources/resource) | resource |
| [azapi_update_resource.fslogix_share_provisioning](https://registry.terraform.io/providers/azure/azapi/latest/docs/resources/update_resource) | resource |
| [azuread_group.app_users](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/resources/group) | resource |
| [azuread_group.avd_host_group](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/resources/group) | resource |
| [azuread_group.desktop_users](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/resources/group) | resource |
| [azurerm_key_vault.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/key_vault) | resource |
| [azurerm_key_vault_secret.host_pool_admin_password](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/key_vault_secret) | resource |
| [azurerm_key_vault_secret.host_pool_admin_username](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/key_vault_secret) | resource |
| [azurerm_monitor_data_collection_rule.avd_insights](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/monitor_data_collection_rule) | resource |
| [azurerm_resource_group.fslogix](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/resource_group) | resource |
| [azurerm_resource_group.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/resource_group) | resource |
| [azurerm_role_assignment.app_avd_user](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.app_vmlogin](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.avd_network_contributor](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.desktop_avd_user](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.desktop_vmlogin](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.fslogix_administrators](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.fslogix_users](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.pool_compute_contributor](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.pool_custom_image_reader](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.pool_network_contributor](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.pool_vault_secrets_user](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_storage_share.fslogix](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/storage_share) | resource |
| [azurerm_virtual_desktop_application.apps](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_desktop_application) | resource |
| [azurerm_virtual_desktop_application_group.app](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_desktop_application_group) | resource |
| [azurerm_virtual_desktop_application_group.desktop](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_desktop_application_group) | resource |
| [azurerm_virtual_desktop_scaling_plan.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_desktop_scaling_plan) | resource |
| [azurerm_virtual_desktop_workspace.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_desktop_workspace) | resource |
| [azurerm_virtual_desktop_workspace_application_group_association.app](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_desktop_workspace_application_group_association) | resource |
| [azurerm_virtual_desktop_workspace_application_group_association.desktop](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_desktop_workspace_application_group_association) | resource |
| [random_password.main](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/password) | resource |
| [azapi_resource_list.desktops](https://registry.terraform.io/providers/azure/azapi/latest/docs/data-sources/resource_list) | data source |
| [azapi_resource_list.image_offer_sku_versions](https://registry.terraform.io/providers/azure/azapi/latest/docs/data-sources/resource_list) | data source |
| [azapi_resource_list.image_offer_skus](https://registry.terraform.io/providers/azure/azapi/latest/docs/data-sources/resource_list) | data source |
| [azuread_groups.app_groups](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/data-sources/groups) | data source |
| [azuread_groups.desktop_groups](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/data-sources/groups) | data source |
| [azuread_users.app_users](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/data-sources/users) | data source |
| [azuread_users.desktop_users](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/data-sources/users) | data source |
| [azurerm_client_config.current](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/client_config) | data source |
| [azurerm_subscription.current](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/subscription) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_name"></a> [name](#input\_name) | shortname og the hostpool. eg. aksmgt, sqlmgt | `string` | n/a | yes |
| <a name="input_subnet_id"></a> [subnet\_id](#input\_subnet\_id) | The ID of the subnet that the host pool should use | `string` | n/a | yes |
| <a name="input_subscription_name"></a> [subscription\_name](#input\_subscription\_name) | Name of the subscription | `string` | n/a | yes |
| <a name="input_app_application_group_name"></a> [app\_application\_group\_name](#input\_app\_application\_group\_name) | Name of the remote application group | `string` | `"apps"` | no |
| <a name="input_app_group_description"></a> [app\_group\_description](#input\_app\_group\_description) | Optional description for the remote application group | `string` | `null` | no |
| <a name="input_app_group_friendly_name"></a> [app\_group\_friendly\_name](#input\_app\_group\_friendly\_name) | Optional friendly name for the remote application group | `string` | `null` | no |
| <a name="input_app_groups"></a> [app\_groups](#input\_app\_groups) | List of AAD groups to assign to the remote application group | `list(string)` | `[]` | no |
| <a name="input_app_users"></a> [app\_users](#input\_app\_users) | List of AAD users to assign to the remote application group | `list(string)` | `[]` | no |
| <a name="input_applications"></a> [applications](#input\_applications) | Map of applications to assign to the remote application group. Key is the application name, value is a map of properties. See https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_desktop_application for more information | `map(map(string))` | `{}` | no |
| <a name="input_assign_avd_vnet_permission"></a> [assign\_avd\_vnet\_permission](#input\_assign\_avd\_vnet\_permission) | If true, the module will assign the 'Network Contributor' role to the AVD service principal for the vnet. | `bool` | `true` | no |
| <a name="input_assign_compute_permission"></a> [assign\_compute\_permission](#input\_assign\_compute\_permission) | If true, the module will assign the 'Desktop Virtualization Virtual Machine Contributor' role to the Host Pool managed identity for the specified resource group. | `bool` | `true` | no |
| <a name="input_assign_custom_image_permission"></a> [assign\_custom\_image\_permission](#input\_assign\_custom\_image\_permission) | If true and hostconfig\_image\_type is Custom, assigns the 'Reader' role to the host pool managed identity on the Azure Compute Gallery (for gallery images) or managed image resource. | `bool` | `true` | no |
| <a name="input_assign_vault_permission"></a> [assign\_vault\_permission](#input\_assign\_vault\_permission) | If true, the module will assign the 'Key Vault Secrets User' role to the Host Pool managed identity for the specified Key Vault. | `bool` | `true` | no |
| <a name="input_assign_vnet_permission"></a> [assign\_vnet\_permission](#input\_assign\_vnet\_permission) | If true, the module will assign the 'Network Contributor' role to the host pool managed identity for the vnet. | `bool` | `true` | no |
| <a name="input_create_app_group"></a> [create\_app\_group](#input\_create\_app\_group) | Whether to create an application group for the host pool | `bool` | `true` | no |
| <a name="input_create_data_collection_rule"></a> [create\_data\_collection\_rule](#input\_create\_data\_collection\_rule) | Whether to create a data collection rule for the host pool to send diagnostics to a Log Analytics workspace | `bool` | `true` | no |
| <a name="input_custom_rdp_properties"></a> [custom\_rdp\_properties](#input\_custom\_rdp\_properties) | Custom RDP properties for the hostpool. See https://docs.microsoft.com/en-us/azure/virtual-desktop/customize-rdp-properties | `string` | `""` | no |
| <a name="input_default_desktop_display_name"></a> [default\_desktop\_display\_name](#input\_default\_desktop\_display\_name) | Optional display name for the default desktop | `string` | `null` | no |
| <a name="input_desktop_application_group_name"></a> [desktop\_application\_group\_name](#input\_desktop\_application\_group\_name) | Name of the desktop application group | `string` | `"desktop"` | no |
| <a name="input_desktop_group_description"></a> [desktop\_group\_description](#input\_desktop\_group\_description) | Optional description for the desktop application group | `string` | `null` | no |
| <a name="input_desktop_group_friendly_name"></a> [desktop\_group\_friendly\_name](#input\_desktop\_group\_friendly\_name) | Optional friendly name for the desktop application group | `string` | `null` | no |
| <a name="input_desktop_groups"></a> [desktop\_groups](#input\_desktop\_groups) | List of AAD groups to assign to the desktop application group | `list(string)` | `[]` | no |
| <a name="input_desktop_users"></a> [desktop\_users](#input\_desktop\_users) | List of AAD users to assign to the desktop application group | `list(string)` | `[]` | no |
| <a name="input_enable_scaling"></a> [enable\_scaling](#input\_enable\_scaling) | Enable a default scaling of the hostpool | `bool` | `true` | no |
| <a name="input_entra_id_host_group_prefix"></a> [entra\_id\_host\_group\_prefix](#input\_entra\_id\_host\_group\_prefix) | Prefix for the host group name in Entra ID | `string` | `"MDM Windows 11 AVD Devices"` | no |
| <a name="input_fslogix"></a> [fslogix](#input\_fslogix) | Optional private cloud-only Entra FSLogix storage and rendered host bootstrap. Null leaves all existing module behavior unchanged. Group maps use stable caller-chosen keys and Entra object IDs as values. | <pre>object({<br/>    storage_account_name       = string<br/>    private_endpoint_subnet_id = string<br/>    private_dns_zone_id        = optional(string)<br/>    user_group_ids             = map(string)<br/>    administrator_group_ids    = map(string)<br/>    create_resource_group      = optional(bool, true)<br/>    resource_group_name        = optional(string)<br/>    location                   = optional(string)<br/>    replication_type           = optional(string, "ZRS")<br/>    share_name                 = optional(string, "profiles")<br/>    quota_gib                  = optional(number, 100)<br/>    # Provisioned v2 (e.g. PremiumV2_ZRS) applies only to new accounts; changing it replaces the account.<br/>    provisioned_billing_model_version = optional(string)<br/>    provisioned_iops                  = optional(number)<br/>    provisioned_bandwidth_mibps       = optional(number)<br/>    smb_security_profile              = optional(string, "maximum_security")<br/>    smb_settings = optional(object({<br/>      versions                        = list(string)<br/>      authentication_types            = list(string)<br/>      kerberos_ticket_encryption_type = list(string)<br/>      channel_encryption_type         = list(string)<br/>    }))<br/>  })</pre> | `null` | no |
| <a name="input_group_type"></a> [group\_type](#input\_group\_type) | What types of application groups to create. Can create dektop, remote app or both | `string` | `"Desktop"` | no |
| <a name="input_hostconfig_canary_policy"></a> [hostconfig\_canary\_policy](#input\_hostconfig\_canary\_policy) | Whether to provision a canary VM: Always, Auto, or Never. | `string` | `"Never"` | no |
| <a name="input_hostconfig_custom_configuration_script_url"></a> [hostconfig\_custom\_configuration\_script\_url](#input\_hostconfig\_custom\_configuration\_script\_url) | Publicly reachable HTTPS URL of a custom configuration PowerShell script. Use immutable, secret-free content. Null omits the property. | `string` | `null` | no |
| <a name="input_hostconfig_custom_image_id"></a> [hostconfig\_custom\_image\_id](#input\_hostconfig\_custom\_image\_id) | Resource ID of an Azure Compute Gallery image version (recommended), gallery image definition, or managed image when hostconfig\_image\_type is Custom. Must be null when hostconfig\_image\_type is Marketplace. | `string` | `null` | no |
| <a name="input_hostconfig_delete_original_vm"></a> [hostconfig\_delete\_original\_vm](#input\_hostconfig\_delete\_original\_vm) | Delete original VMs during session host updates. Set false to retain deallocated originals; this does not protect resources from Terraform destroy. | `bool` | `true` | no |
| <a name="input_hostconfig_disk_type"></a> [hostconfig\_disk\_type](#input\_hostconfig\_disk\_type) | The type of disk to use for the virtual machines in the host pool. | `string` | `"StandardSSD_LRS"` | no |
| <a name="input_hostconfig_failed_session_host_cleanup_policy"></a> [hostconfig\_failed\_session\_host\_cleanup\_policy](#input\_hostconfig\_failed\_session\_host\_cleanup\_policy) | Cleanup policy for failed session host provisioning: KeepAll, KeepNone, or KeepOne. | `string` | `"KeepOne"` | no |
| <a name="input_hostconfig_image_offer"></a> [hostconfig\_image\_offer](#input\_hostconfig\_image\_offer) | The offer of the image to use for the virtual machines in the host pool. | `string` | `"windows-11"` | no |
| <a name="input_hostconfig_image_publisher"></a> [hostconfig\_image\_publisher](#input\_hostconfig\_image\_publisher) | The publisher of the image to use for the virtual machines in the host pool. | `string` | `"MicrosoftWindowsDesktop"` | no |
| <a name="input_hostconfig_image_publisher_location"></a> [hostconfig\_image\_publisher\_location](#input\_hostconfig\_image\_publisher\_location) | The location of the image publisher to use for the virtual machines in the host pool. NOTE: Must be in CamelCase | `string` | `"NorwayEast"` | no |
| <a name="input_hostconfig_image_sku"></a> [hostconfig\_image\_sku](#input\_hostconfig\_image\_sku) | The SKU of the image to use for the virtual machines in the host pool. | `string` | `"avd-latest"` | no |
| <a name="input_hostconfig_image_type"></a> [hostconfig\_image\_type](#input\_hostconfig\_image\_type) | The type of image to use for session hosts: Marketplace or Custom. | `string` | `"Marketplace"` | no |
| <a name="input_hostconfig_image_version"></a> [hostconfig\_image\_version](#input\_hostconfig\_image\_version) | The version of the image to use for the virtual machines in the host pool. | `string` | `"latest"` | no |
| <a name="input_hostconfig_instance_count"></a> [hostconfig\_instance\_count](#input\_hostconfig\_instance\_count) | The number of instances to create for the virtual machines in the host pool. | `number` | `1` | no |
| <a name="input_hostconfig_logoff_delay_minutes"></a> [hostconfig\_logoff\_delay\_minutes](#input\_hostconfig\_logoff\_delay\_minutes) | Grace period before signing users out during a session host update, from 0 to 60 minutes. | `number` | `10` | no |
| <a name="input_hostconfig_logoff_message"></a> [hostconfig\_logoff\_message](#input\_hostconfig\_logoff\_message) | Sign-out notification for session host updates, at most 260 characters. | `string` | `"AVD oppdateres, du blir logget av om 10 minutter"` | no |
| <a name="input_hostconfig_max_vms_removed"></a> [hostconfig\_max\_vms\_removed](#input\_hostconfig\_max\_vms\_removed) | Maximum number of session hosts unavailable concurrently during an update. | `number` | `2` | no |
| <a name="input_hostconfig_mdm_guid"></a> [hostconfig\_mdm\_guid](#input\_hostconfig\_mdm\_guid) | The MDM GUID to use for the virtual machines in the host pool to join Intune | `string` | `"0000000a-0000-0000-c000-000000000000"` | no |
| <a name="input_hostconfig_provisioning_enabled"></a> [hostconfig\_provisioning\_enabled](#input\_hostconfig\_provisioning\_enabled) | Create session host configuration and management resources. Set false only for initial preparation before enabling provisioning; disabling later removes these resources. | `bool` | `true` | no |
| <a name="input_hostconfig_secure_boot_enabled"></a> [hostconfig\_secure\_boot\_enabled](#input\_hostconfig\_secure\_boot\_enabled) | Whether Secure Boot is enabled for the virtual machines. | `bool` | `true` | no |
| <a name="input_hostconfig_security_type"></a> [hostconfig\_security\_type](#input\_hostconfig\_security\_type) | The security type for the virtual machines. TrustedLaunch enables Secure Boot and vTPM by default. | `string` | `"TrustedLaunch"` | no |
| <a name="input_hostconfig_set_drain_mode"></a> [hostconfig\_set\_drain\_mode](#input\_hostconfig\_set\_drain\_mode) | Place newly provisioned session hosts in drain mode until an operator verifies readiness and allows new sessions. | `bool` | `false` | no |
| <a name="input_hostconfig_vm_size"></a> [hostconfig\_vm\_size](#input\_hostconfig\_vm\_size) | The size of the virtual machines in the host pool. | `string` | `"Standard_D4as_v6"` | no |
| <a name="input_hostconfig_vtpm_enabled"></a> [hostconfig\_vtpm\_enabled](#input\_hostconfig\_vtpm\_enabled) | Whether virtual TPM is enabled for the virtual machines. | `bool` | `true` | no |
| <a name="input_hostpool_description"></a> [hostpool\_description](#input\_hostpool\_description) | A description of the hostpool | `string` | `null` | no |
| <a name="input_hostpool_friendly_name"></a> [hostpool\_friendly\_name](#input\_hostpool\_friendly\_name) | A recognisable name for the workspace | `string` | `null` | no |
| <a name="input_hostpool_location"></a> [hostpool\_location](#input\_hostpool\_location) | location for workspace and hostpool | `string` | `"westeurope"` | no |
| <a name="input_key_vault_id"></a> [key\_vault\_id](#input\_key\_vault\_id) | Optional. The ID of an existing Key Vault that will be used for the host pool. | `string` | `null` | no |
| <a name="input_kv_password_secret_id"></a> [kv\_password\_secret\_id](#input\_kv\_password\_secret\_id) | Optional. The ID of the password secret in the Key Vault. | `string` | `null` | no |
| <a name="input_kv_username_secret_id"></a> [kv\_username\_secret\_id](#input\_kv\_username\_secret\_id) | Optional. The ID of the username secret in the Key Vault. | `string` | `null` | no |
| <a name="input_load_balancer_type"></a> [load\_balancer\_type](#input\_load\_balancer\_type) | The type of load balancing to use for a host pool. Possible values are: BreadthFirst, DepthFirst, Persistent | `string` | `"DepthFirst"` | no |
| <a name="input_location"></a> [location](#input\_location) | location for storage account | `string` | `"norwayeast"` | no |
| <a name="input_log_analytics_workspace_id"></a> [log\_analytics\_workspace\_id](#input\_log\_analytics\_workspace\_id) | The ID of the Log Analytics workspace to send diagnostics to | `string` | `null` | no |
| <a name="input_maximum_sessions_allowed"></a> [maximum\_sessions\_allowed](#input\_maximum\_sessions\_allowed) | The maximum number of sessions allowed on a host in a host pool. This property is only applicable for session-based desktops. | `number` | `6` | no |
| <a name="input_preferred_app_group_type"></a> [preferred\_app\_group\_type](#input\_preferred\_app\_group\_type) | The type of preferred application group type. Possible values are: Desktop, RailApplications | `string` | `"RailApplications"` | no |
| <a name="input_scaling_description"></a> [scaling\_description](#input\_scaling\_description) | An optional description for the scaling configuration | `string` | `null` | no |
| <a name="input_scaling_friendly_name"></a> [scaling\_friendly\_name](#input\_scaling\_friendly\_name) | An optional friendly name for the scaling configuration | `string` | `null` | no |
| <a name="input_scaling_schedules"></a> [scaling\_schedules](#input\_scaling\_schedules) | Optionally create your own scaling schedules. See https://learn.microsoft.com/en-us/azure/virtual-desktop/autoscale-scaling-plan#configure-a-schedule | <pre>map(object({<br/>    days_of_week                         = list(string)<br/>    ramp_up_start_time                   = string<br/>    ramp_up_load_balancing_algorithm     = optional(string)<br/>    ramp_up_minimum_hosts_percent        = optional(number)<br/>    ramp_up_capacity_threshold_percent   = number<br/>    peak_start_time                      = string<br/>    peak_load_balancing_algorithm        = optional(string)<br/>    ramp_down_start_time                 = string<br/>    ramp_down_load_balancing_algorithm   = optional(string)<br/>    ramp_down_minimum_hosts_percent      = number<br/>    ramp_down_force_logoff_users         = bool<br/>    ramp_down_wait_time_minutes          = number<br/>    ramp_down_notification_message       = optional(string, "This host will soon shutdown. Save your work and sign out.")<br/>    ramp_down_capacity_threshold_percent = optional(number)<br/>    ramp_down_stop_hosts_when            = string<br/>    off_peak_start_time                  = string<br/>    off_peak_load_balancing_algorithm    = optional(string)<br/>  }))</pre> | <pre>{<br/>  "Sunday-patch": {<br/>    "days_of_week": [<br/>      "Sunday"<br/>    ],<br/>    "off_peak_start_time": "12:45",<br/>    "peak_start_time": "10:01",<br/>    "ramp_down_capacity_threshold_percent": 100,<br/>    "ramp_down_force_logoff_users": true,<br/>    "ramp_down_minimum_hosts_percent": 0,<br/>    "ramp_down_start_time": "12:30",<br/>    "ramp_down_stop_hosts_when": "ZeroActiveSessions",<br/>    "ramp_down_wait_time_minutes": 10,<br/>    "ramp_up_capacity_threshold_percent": 100,<br/>    "ramp_up_minimum_hosts_percent": 100,<br/>    "ramp_up_start_time": "10:00",<br/>    "scaling_timezone": "UTC"<br/>  },<br/>  "Weekdays": {<br/>    "days_of_week": [<br/>      "Monday",<br/>      "Tuesday",<br/>      "Wednesday",<br/>      "Thursday",<br/>      "Friday"<br/>    ],<br/>    "off_peak_start_time": "17:30",<br/>    "peak_start_time": "08:00",<br/>    "ramp_down_capacity_threshold_percent": 100,<br/>    "ramp_down_force_logoff_users": true,<br/>    "ramp_down_minimum_hosts_percent": 0,<br/>    "ramp_down_start_time": "16:45",<br/>    "ramp_down_stop_hosts_when": "ZeroActiveSessions",<br/>    "ramp_down_wait_time_minutes": 30,<br/>    "ramp_up_capacity_threshold_percent": 50,<br/>    "ramp_up_minimum_hosts_percent": 0,<br/>    "ramp_up_start_time": "07:00"<br/>  }<br/>}</pre> | no |
| <a name="input_scaling_timezone"></a> [scaling\_timezone](#input\_scaling\_timezone) | The time zone to use for the scaling configuration | `string` | `"W. Europe Standard Time"` | no |
| <a name="input_start_vm_on_connect"></a> [start\_vm\_on\_connect](#input\_start\_vm\_on\_connect) | Should the VMs be started when a user connects to the hostpool | `bool` | `true` | no |
| <a name="input_validate_environment"></a> [validate\_environment](#input\_validate\_environment) | Should the hostpool be a validation environment. Should not be enabled in production | `bool` | `false` | no |
| <a name="input_vm_name_prefix"></a> [vm\_name\_prefix](#input\_vm\_name\_prefix) | If you don't want a dynamically generated name prefix, specify it here. AVD names session hosts '<prefix>-<n>' with an unpadded sequential number starting at 0 (e.g. prefix-0, prefix-1). | `string` | `""` | no |
| <a name="input_workspace_description"></a> [workspace\_description](#input\_workspace\_description) | A description of the workspace | `string` | `null` | no |
| <a name="input_workspace_friendly_name"></a> [workspace\_friendly\_name](#input\_workspace\_friendly\_name) | A recognisable name for the workspace | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_app_group"></a> [app\_group](#output\_app\_group) | n/a |
| <a name="output_desktop_connection_uri"></a> [desktop\_connection\_uri](#output\_desktop\_connection\_uri) | Workaround to connect directly to the Desktops using their AVD objectIds, keyed by desktop name. See https://learn.microsoft.com/en-us/azure/virtual-desktop/preferred-application-group-type#expected-behavior for details |
| <a name="output_desktop_group"></a> [desktop\_group](#output\_desktop\_group) | n/a |
| <a name="output_fslogix"></a> [fslogix](#output\_fslogix) | Persistent profile storage contract, or null when disabled. Resource IDs use ARM scopes; profile\_path is the SMB UNC. |
| <a name="output_fslogix_bootstrap"></a> [fslogix\_bootstrap](#output\_fslogix\_bootstrap) | Canonical template path plus fully rendered secret-free PowerShell and deterministic version/content hashes, or null when disabled. Publish content, not the unrendered source\_path. |
| <a name="output_host_group"></a> [host\_group](#output\_host\_group) | Dynamic Entra device group for session hosts; use object\_id and display\_name for Intune assignments. |
| <a name="output_hostconfig"></a> [hostconfig](#output\_hostconfig) | Session host configuration resource, or null during initial preparation. |
| <a name="output_hostpool"></a> [hostpool](#output\_hostpool) | n/a |
| <a name="output_key_vault_id"></a> [key\_vault\_id](#output\_key\_vault\_id) | n/a |
| <a name="output_resource_group"></a> [resource\_group](#output\_resource\_group) | n/a |
| <a name="output_workspace"></a> [workspace](#output\_workspace) | n/a |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## 1.12.0 (2026-12-11)
* PR [#28](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/28) - Add custom Azure Compute Gallery image support for session host configuration

```
Add support for custom Azure Compute Gallery images (and managed images) in AVD Session Host Configuration via hostconfig_image_type, hostconfig_custom_image_id, and assign_custom_image_permission, while preserving Marketplace image defaults.
```

## 1.11.0 (2026-12-09)
* PR [#26](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/26) - Allow 10-character AVD host pool short names

```
Allow AVD host pool short names up to 10 characters. The effective VM name prefix remains limited to 11 characters.
```

## 1.9.0 (2026-10-29)
* PR [#21](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/21) - Trigger new release

```
Update fslogix compat
```

## 1.8.0 (2026-10-27)
* PR [#16](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/16) - feat: optional persistent FSLogix profiles and reusable host bootstrap

```
Add optional private FSLogix profile storage and reusable immutable host bootstrap while preserving existing module defaults.
```

## 1.7.0 (2026-10-27)
* PR [#15](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/15) - feat: add staged AVD host provisioning and lifecycle controls

```
Add optional staged session host provisioning, custom PowerShell bootstrap, initial drain, original VM retention, update batch, cleanup/canary, and sign-out controls while preserving existing defaults and resource state. Expose the dynamic Entra host group and match custom VM prefixes in device membership. Update reusable workflow release pins and add credential-free module validation in CI.
```

## 1.6.0 (2026-08-18)
* PR [#14](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/14) - Enable Trusted Launch by default

```
Enable Trusted Launch, Secure Boot, and vTPM by default for session hosts.
```

## 1.5.0 (2026-07-29)
* PR [#13](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/13) - 5.0 upgrade

```
Support azurerm 5.x
```

## 1.4.0 (2026-05-07)
* PR [#12](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/12) - Improve outputs

```
Windows App can no longer show both Desktop and RemoteApp, ref https://learn.microsoft.com/en-us/azure/virtual-desktop/preferred-application-group-type#expected-behavior

But it is possible to connect via both methods as  described here
https://learn.microsoft.com/en-us/azure/virtual-desktop/uri-scheme
```

## 1.3.0 (2026-04-14)
* PR [#11](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/11) - add option to override default desktop name

```
add option to override default desktop name
```

## 1.2.3 (2026-03-20)
* PR [#10](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/10) - fix output

```
fix output
```

## 1.2.2 (2026-03-20)
* PR [#9](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/9) - output created entra id groups

```
output created entra id groups
```

## 1.2.1 (2026-01-09)
* PR [#8](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/8) - fix-dcr-location

```
Use default location, DCR must be in same location as log workspace
```

## 1.2.0 (2026-01-09)
* PR [#7](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/7) - add-optional-data-collection-rule

```
Create optional Data Collection Rule for the host pool.
Needed for using AVD insights.
```

## 1.1.3 (2025-11-06)
* PR [#6](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/6) - fix-name-constraint

```
Workaround for vm prefix name constraint
```

## 1.1.2 (2025-11-05)
* PR [#5](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/5) - fix-vnet-assignment

```
Separate vnet assignment of host pool identity and AVD service principal
```

## 1.1.1 (2025-11-03)
* PR [#4](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/4) - set default for maximum_sessions_allowed

```
set default for maximum_sessions_allowed
```

## 1.1.0 (2025-11-01)
* PR [#3](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/3) - add-dynamic-image-sku-version-lookup

```
Add dynamic lookup of latest sku and version for host config images
```

## 1.0.1 (2025-10-30)
* PR [#2](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/2) - fix-depends-on

```
Add depends_on, so permission is assigned before resource creation
```

## 1.0.0 (2025-10-29)
* PR [#1](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/1) - Add module

```
Added the module
```