The module needs to reference an artifacts folder. This folder contains files with information about what should be published and configured in APIM. For detailed information, please refer to [What can be managed by APIM APIOps?](02-What-can-be-managed-by-APIM-APIOps%3F).

The path to the artifacts folder is configurable through the `artifacts_path` variable. By default, this path points to a folder named `artifacts`, which should be relative to your Terraform root module. Please consult the [examples](03-Examples) for further guidance.

The artifacts folder should include the following subfolders:
- `apis`
- `apiVersionSets`
- `backends`
- `certificates`
- `groups`
- `namedValues`
- `products`
- `tags`

It also may include the following subfolders:

- `apis/<api-name>/operations`
  - when you need to create extra API Operations or modify policies on individual operations.
- `gateways`
  - when you need to configure self hosted gateways.
- `policyFragments`
  - when you need to create Policy Fragments definition for policies reuse.

To simplify the creation of this folder structure, you can utilize the script `create-artifacts-folders.sh` located in `terraform-azurerm-apim-apiops/tree/main/tools/create-artifacts-folders/create-artifacts-folders.sh`.
Run this script in your root module path.
