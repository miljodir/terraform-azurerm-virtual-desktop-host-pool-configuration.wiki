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
  source = "git@github.com:miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration?ref=0.2.0"

  # also any inputs for the module (see below)
}
```

# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

No providers.

## Modules

No modules.

## Resources

No resources.

## Inputs

No inputs.

## Outputs

No outputs.
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## 0.2.0 (2026-12-11)
* PR [#28](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/28) - Add custom Azure Compute Gallery image support for session host configuration

```
Add support for custom Azure Compute Gallery images (and managed images) in AVD Session Host Configuration via hostconfig_image_type, hostconfig_custom_image_id, and assign_custom_image_permission, while preserving Marketplace image defaults.
```

## 0.1.0 (2026-12-09)
* PR [#26](https://github.com/miljodir/terraform-azurerm-virtual-desktop-host-pool-configuration/pull/26) - Allow 10-character AVD host pool short names

```
Allow AVD host pool short names up to 10 characters. The effective VM name prefix remains limited to 11 characters.
```