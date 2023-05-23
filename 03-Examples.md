Please see the [examples folder](https://github.com/robertbrandso/terraform-azurerm-apim-apiops/tree/main/examples) for an example with both Terraform configuration and examples in the artifacts folder.

Check out [What can be managed by APIM APIOps?](02-What-can-be-managed-by-APIM-APIOps%3F) for detailed information about configuration files in the artifacts folder.

Below is a couple of Terraform configuration examples on how to call the module, but without the artifacts configuration files.

# Example with minimum Terraform configuration

In the following example the APIM [configuration files needs to be stored in a folder called `artifacts`](01-Artifacts-folder) relative to the root module since this is the default path.

```hcl
provider "azurerm" {
  features {}
}

module "apiops" {
  source  = "robertbrandso/apim-apiops/azurerm"
  version = "1.0.0"

  # API Management
  api_management_name                = "apim-example-prod"
  api_management_resource_group_name = "rg-example-apim-prod"
}
```

# Example with all Terraform configuration

In this example we provide a custom path to our [artifacts folder](01-Artifacts-folder), we're allowing to have APIs without a given path and have a reference to an Application Insights resource.

Reference to Application Insights is only needed if diagnstic logs are configured in any of your API.

```hcl
provider "azurerm" {
  features {}
}

module "apiops" {
  source  = "robertbrandso/apim-apiops/azurerm"
  version = "1.0.0"

  # Basics
  artifacts_path         = "my-custom-folder-path/apim-artifacts"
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
