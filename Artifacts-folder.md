The module needs to reference an artifact folder. The artifacts folder holds files with information about what should be published and configured in APIM. Please check out [What can be managed by APIM APIOps?](#what-can-be-managed-by-apim-apiops) for detailed information.

The path to the artifacts folder is configurable through the `artifacts_path` variable. The path defaults to a folder called `artifacts`, which should be relative to your Terraform root module. Please see [examples](#examples) for more information.

The artifacts folder should contain the following subfolders:
* `apis`
* `apiVersionSets`
* `backends`
* `certificates`
* `groups`
* `namedValues`
* `products`
* `tags`

The script [create-artifacts-folders.sh](./tools/create-artifacts-folders/create-artifacts-folders.sh) is a simple script that creates the folder structure for you. Run the script in your root module path.