Please see the [examples folder](https://github.com/msterin/terraform-azurerm-apim-apiops/tree/main/examples) for an example with both Terraform configuration and examples in the artifacts folder.

Check out [What can be managed by APIM APIOps?](02-What-can-be-managed-by-APIM-APIOps%3F) for detailed information about configuration files in the artifacts folder.

Below is a couple of Terraform configuration examples on how to call the module, but without the artifacts configuration files.

# Example 1: Minimum module configuration

In the following example the APIM [configuration files needs to be stored in a folder called `artifacts`](01-Artifacts-folder) relative to the root module since this is the default path.

```hcl
module "apiops" {
  source  = "msterin/apim-apiops/azurerm"
  version = "1.3.4"

  # API Management
  api_management_name                = "apim-example-prod"
  api_management_resource_group_name = "rg-example-apim-prod"
}
```

# Example 2: More module configuration

In this example, we provide a custom path to our [artifacts folder](01-Artifacts-folder), allowing APIs without a specified path and including a reference to an Application Insights resource.

A reference to Application Insights is only necessary if diagnostic logs are configured for any of your APIs.

```hcl
module "apiops" {
  source  = "msterin/apim-apiops/azurerm"
  version = "1.3.4"

  # Basics
  artifacts_path         = "../apim-config-artifacts"
  allow_api_without_path = true

  # API Management
  api_management_name                = "apim-example-prod"
  api_management_resource_group_name = "rg-example-apim-prod"

  # Application Insights
  ## Only needed if diagnostic logs are configured on an API
  application_insights_name                = "appi-apim-example-prod"
  application_insights_resource_group_name = "rg-example-apim-prod"
}
```

# Example 3: Custom filenames for specification files

In this example, we configure custom filenames for our API specification files. For instance, we can differentiate specification files between our runtime environments.

This custom filename customization can be applied to all files. Please refer to the [Terraform configuration documentation](05-Terraform-configuration) for details.


```hcl
module "apiops" {
  source  = "msterin/apim-apiops/azurerm"
  version = "1.3.4"

  # API Management
  api_management_name                = "apim-example-${var.environment}"
  api_management_resource_group_name = "rg-example-apim-${var.environment}"

  # Custom filenames
  api_specification_filename = "specification-${var.environment}.yaml"
}
```

# Example 4: Custom filenames for specification files and policy files

In this example, we configure custom filenames for our API specification files and API policy files. For instance, we can differentiate specification files between our runtime environments. For environments where the policy is the same, we will use symlinks so each environment has a specific custom name for policies.

We also pass template variables so ${environment} in all files will be expanded into the current environment as configured in `var.environment`

```hcl
module "apiops" {
  source  = "msterin/apim-apiops/azurerm"
  version = "1.3.4"

  # API Management
  api_management_name                = "apim-example-${var.environment}"
  api_management_resource_group_name = "rg-example-apim-${var.environment}"

  # Custom filename
  api_specification_filename = "specification-${var.environment}.json"
  api_policy_filename             = "policy-${var.environment}.xml"

  template_variables = {
    environment = var.environment
  }
}
```
