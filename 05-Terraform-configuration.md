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

- <a name="provider_random"></a> [random](#provider\_random)

# Modules

No modules.

# Resources

The following resources are used by this module:

- [azurerm_api_management_api.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_api) (resource)
- [azurerm_api_management_api_diagnostic.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_api_diagnostic) (resource)
- [azurerm_api_management_api_operation.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_api_operation) (resource)
- [azurerm_api_management_api_operation_policy.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_api_operation_policy) (resource)
- [azurerm_api_management_api_policy.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_api_policy) (resource)
- [azurerm_api_management_api_tag.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_api_tag) (resource)
- [azurerm_api_management_api_version_set.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_api_version_set) (resource)
- [azurerm_api_management_backend.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_backend) (resource)
- [azurerm_api_management_certificate.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_certificate) (resource)
- [azurerm_api_management_gateway.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_gateway) (resource)
- [azurerm_api_management_gateway_api.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_gateway_api) (resource)
- [azurerm_api_management_group.aad](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_group) (resource)
- [azurerm_api_management_group.local](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_group) (resource)
- [azurerm_api_management_logger.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_logger) (resource)
- [azurerm_api_management_named_value.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_named_value) (resource)
- [azurerm_api_management_policy_fragment.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_policy_fragment) (resource)
- [azurerm_api_management_product.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_product) (resource)
- [azurerm_api_management_product_api.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_product_api) (resource)
- [azurerm_api_management_product_group.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_product_group) (resource)
- [azurerm_api_management_product_policy.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_product_policy) (resource)
- [azurerm_api_management_product_tag.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_product_tag) (resource)
- [azurerm_api_management_tag.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/api_management_tag) (resource)
- [random_string.logger_suffix](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/string) (resource)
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

## <a name="input_api_information_filename"></a> [api\_information\_filename](#input\_api\_information\_filename)

Description: (Optional) Filename for the API configuration file.

Type: `string`

Default: `"apiInformation.json"`

## <a name="input_api_operation_filename"></a> [api\_operation\_filename](#input\_api\_operation\_filename)

Description: (Optional) Filename for the API operation configuration file.

Type: `string`

Default: `"operationInformation.json"`

## <a name="input_api_policy_filename"></a> [api\_policy\_filename](#input\_api\_policy\_filename)

Description: (Optional) Filename for the API policy XML file.

Type: `string`

Default: `"policy.xml"`

## <a name="input_api_specification_filename"></a> [api\_specification\_filename](#input\_api\_specification\_filename)

Description: (Optional) Filename for the API specification JSON or YAML file.

Type: `string`

Default: `"specification.json"`

## <a name="input_api_version_set_information_filename"></a> [api\_version\_set\_information\_filename](#input\_api\_version\_set\_information\_filename)

Description: (Optional) Filename for the API Version Set configuration file.

Type: `string`

Default: `"apiVersionSetInformation.json"`

## <a name="input_application_insights_logger_name"></a> [application\_insights\_logger\_name](#input\_application\_insights\_logger\_name)

Description: (Optional) The logger name to use for diagnostic logs. Needs to be unique per module call. If not passed, a random hash will be used.

Type: `string`

Default: `null`

## <a name="input_application_insights_name"></a> [application\_insights\_name](#input\_application\_insights\_name)

Description: (Optional) The name of the Application Insights component used for diagnostic logs.

Type: `string`

Default: `null`

## <a name="input_application_insights_resource_group_name"></a> [application\_insights\_resource\_group\_name](#input\_application\_insights\_resource\_group\_name)

Description: (Optional) The name of the Resource Group in which the Application Insights component exists.

Type: `string`

Default: `null`

## <a name="input_artifacts_path"></a> [artifacts\_path](#input\_artifacts\_path)

Description: (Required) Artifacts folder path. Path should be relative to your root module path.

Type: `string`

Default: `"artifacts"`

## <a name="input_backend_information_filename"></a> [backend\_information\_filename](#input\_backend\_information\_filename)

Description: (Optional) Filename for the backend configuration file.

Type: `string`

Default: `"backendInformation.json"`

## <a name="input_certificates_information_filename"></a> [certificates\_information\_filename](#input\_certificates\_information\_filename)

Description: (Optional) Filename for the certificates configuration file.

Type: `string`

Default: `"certificatesInformation.json"`

## <a name="input_gateway_information_filename"></a> [gateway\_information\_filename](#input\_gateway\_information\_filename)

Description: (Optional) Filename for the gateway configuration file.

Type: `string`

Default: `"gatewayInformation.json"`

## <a name="input_groups_information_filename"></a> [groups\_information\_filename](#input\_groups\_information\_filename)

Description: (Optional) Filename for the groups configuration file.

Type: `string`

Default: `"groupsInformation.json"`

## <a name="input_named_value_information_filename"></a> [named\_value\_information\_filename](#input\_named\_value\_information\_filename)

Description: (Optional) Filename for the named value configuration file.

Type: `string`

Default: `"namedValueInformation.json"`

## <a name="input_policy_fragment_content_filename"></a> [policy\_fragment\_content\_filename](#input\_policy\_fragment\_content\_filename)

Description: (Optional) Filename for the policy fragment XML content file.

Type: `string`

Default: `"policy-fragment.xml"`

## <a name="input_policy_fragment_information_filename"></a> [policy\_fragment\_information\_filename](#input\_policy\_fragment\_information\_filename)

Description: (Optional) Filename for the policy fragment configuration file.

Type: `string`

Default: `"policyFragmentInformation.json"`

## <a name="input_product_information_filename"></a> [product\_information\_filename](#input\_product\_information\_filename)

Description: (Optional) Filename for the product configuration file.

Type: `string`

Default: `"productInformation.json"`

## <a name="input_product_policy_filename"></a> [product\_policy\_filename](#input\_product\_policy\_filename)

Description: (Optional) Filename for the product policy file.

Type: `string`

Default: `"policy.xml"`

## <a name="input_tags_information_filename"></a> [tags\_information\_filename](#input\_tags\_information\_filename)

Description: (Optional) Filename for the tags configuration file.

Type: `string`

Default: `"tagsInformation.json"`

## <a name="input_template_variables"></a> [template\_variables](#input\_template\_variables)

Description: (Optional) A Map of variables to be passed to template expansion. All XML and JSON files are templates. See terraform 'templatefile' for details.

Type: `map(any)`

Default: `{}`

# Outputs

The following outputs are exported:

## <a name="output_api"></a> [api](#output\_api)

Description: n/a

## <a name="output_map"></a> [map](#output\_map)

Description: n/a
<!-- END_TF_DOCS -->