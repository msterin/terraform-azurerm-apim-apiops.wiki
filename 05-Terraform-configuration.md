The following text are generated with the use of [`terraform-docs`](https://terraform-docs.io).

<!--- terraform-docs markdown document . --output-file ../terraform-azurerm-apim-apiops.wiki/05-Terraform-configuration.md --indent 1 -->

<!-- BEGIN_TF_DOCS -->
# Requirements

The following requirements are needed by this module:

- <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) (>= 1.4.0)

- <a name="requirement_azuread"></a> [azuread](#requirement\_azuread) (>= 2.36)

- <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) (>= 3.50)

# Providers

The following providers are used by this module:

- <a name="provider_azuread"></a> [azuread](#provider\_azuread) (>= 2.36)

- <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) (>= 3.50)

# Modules

No modules.

# Resources

The following resources are used by this module:

- [azurerm_api_management_api.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_api) (resource)
- [azurerm_api_management_api_diagnostic.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_api_diagnostic) (resource)
- [azurerm_api_management_api_policy.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_api_policy) (resource)
- [azurerm_api_management_api_tag.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_api_tag) (resource)
- [azurerm_api_management_api_version_set.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_api_version_set) (resource)
- [azurerm_api_management_backend.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_backend) (resource)
- [azurerm_api_management_certificate.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_certificate) (resource)
- [azurerm_api_management_group.aad](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_group) (resource)
- [azurerm_api_management_group.local](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_group) (resource)
- [azurerm_api_management_named_value.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_named_value) (resource)
- [azurerm_api_management_product.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_product) (resource)
- [azurerm_api_management_product_api.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_product_api) (resource)
- [azurerm_api_management_product_group.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_product_group) (resource)
- [azurerm_api_management_product_policy.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_product_policy) (resource)
- [azurerm_api_management_product_tag.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_product_tag) (resource)
- [azurerm_api_management_tag.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_tag) (resource)
- [azuread_client_config.current](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/data-sources/client_config) (data source)
- [azuread_group.apim_groups](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/data-sources/group) (data source)
- [azurerm_api_management.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/api_management) (data source)
- [azurerm_application_insights.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/application_insights) (data source)

# Required Inputs

The following input variables are required:

## <a name="input_api_management_name"></a> [api\_management\_name](#input\_api\_management\_name)

Description: (Required) The name of the API Management Service.

Type: `string`

## <a name="input_api_management_resource_group_name"></a> [api\_management\_resource\_group\_name](#input\_api\_management\_resource\_group\_name)

Description: (Required) The name of the Resource Group in which the API Management Service exists.

Type: `string`

# Optional Inputs

The following input variables are optional (have default values):

## <a name="input_allow_api_without_path"></a> [allow\_api\_without\_path](#input\_allow\_api\_without\_path)

Description: (Optional) Set to 'true' if you want it to be possible to publish API without path / API URL suffix.

Type: `bool`

Default: `false`

## <a name="input_application_insights_name"></a> [application\_insights\_name](#input\_application\_insights\_name)

Description: (Optional) The name of the Application Insights component used for diagnostic logs.

Type: `string`

Default: `null`

## <a name="input_application_insights_resource_group_name"></a> [application\_insights\_resource\_group\_name](#input\_application\_insights\_resource\_group\_name)

Description: (Optional) The name of the Resource Group in which the pplication Insights component exists.

Type: `string`

Default: `null`

## <a name="input_artifacts_path"></a> [artifacts\_path](#input\_artifacts\_path)

Description: (Required) Artifacts folder path. Path should be relative to your root module path.

Type: `string`

Default: `"artifacts"`

# Outputs

No outputs.
<!-- END_TF_DOCS -->