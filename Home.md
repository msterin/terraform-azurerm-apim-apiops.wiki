# Introduction
APIM APIOps allows you to publish and manage your APIs through Azure API Management (APIM) in a GitOps way. This means that all publishing and configuration of the APIs are done through a git repository. This is accomplished through configuration in JSON files, as well as the OpenAPI specification in either JSON or YAML format.

The API developers don't have to have any knowledge about Terraform, since all the configuration are done through JSON files.

The diagram below illustrates the flow of APIM APIOps. If you don't have your own way of running Terraform, you can check out the paragraph about [pipelines](#pipeline) to get a template for Azure Pipelines.

![APIM APIOps flow](./images/apiops-flow.png)

_Visio: [apiops-flow.vsdx](./visio/apiops-flow.vsdx)_

## Inspiration
The inspiration for this project is Microsofts own APIOps tool which is located at [github.com/Azure/apiops](https://github.com/Azure/apiops/).

I tried to follow a lot of the same folder structure in the artifacts folder, and configuration needed in the configuration files, but I have also added some functionality.

The main difference between these two projects is that this APIM APIOps based on Terraform is declarative, while the Microsoft APIOps project mostly relies on git commits. Microsofts project have an option to republish everything in the repo, which is kind of declarative, but is in my opinon not as robust and failsafe as Terraform will be.