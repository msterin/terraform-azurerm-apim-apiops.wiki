Please refer to the subsections below for guidance, additional information, and possibilities. Each category represents areas in Azure API Management (APIM) that can be configured and is represented by its own subsection.

* Each subsection starts with a table that shows the folder where the configuration is done, the required and optional files, along with a corresponding description.
* Under each table in each section, there is a detailed description of functionality and examples with minimum configuration. Where applicable, there are also examples of configurations with all available options.
* Please see the [article about the artifacts folder](01-Artifacts-folder) for information about the folder where the configuration files should be stored.
* All `.json`, `.yaml` and `.xml` files are processed as terraform templates, so `${...}` expressions are interpolated. See [string templates doc](https://developer.hashicorp.com/terraform/language/expressions/strings) for details.  The list of variables is passed to the module via `var.template_variables`

# APIs

| Category | Path | File | Required / Optional | Description |
| -------- | ---- | ---- | ------------------- | ----------- |
| APIs | `<artifacts folder>/apis/<API name>` | `apiInformation.json` | Required | Metadata about the API, such as display name, description, path, version set, etc. |
| APIs | `<artifacts folder>/apis/<API name>` | `specification.json` / `specification.yaml` | Required | [OpenAPI specification](https://spec.openapis.org/oas/latest.html) in either JSON or YAML format. |
| APIs | `<artifacts folder>/apis/<API name>` | `policy.xml` | Optional | Policy for the API itself. |

For each API, a subfolder must be created as shown in the table above, where the name of the subfolder will be the name of the API.

The module can create a new API (in which case `apiInformation.json` and `specification.json` are required and `policy.xml` is optional), or introduce and manage a policy for existing API (in which case `apiInformation.json` and `specification.json` should be omitted and only `policy.xml` should be present)

Although it is possible, the module isn't developed to support GraphQL, SOAP or WebSocket.

## `apiInformation.json`

<details>
<summary>Example with minimum configuration</summary>

```json
{
  "properties": {
    "displayName": "Demo Conference API",
    "description": "A sample API with information related to a technical conference.",
    "path": "conference"
  }
}
```

</details>

<details>
<summary>Example with all configuration</summary>

```json
{
  "properties": {
    "displayName": "Swagger Petstore - OpenAPI 3.0",
    "description": "This is a sample Pet Store Server based on the OpenAPI 3.0 specification.",
    "apiRevision": "1",
    "path": "petstore",
    "apiVersionSet": {
      "version": "v1",
      "versionSetName": "swagger-petstore"
    },
    "subscriptionRequired": true,
    "subscriptionKeyParameterNames": {
      "header": "Ocp-Apim-Subscription-Key",
      "query": "subscription-key"
    },
    "protocols": [
      "https",
      "http"
    ],
    "serviceUrl": "https://petstore3.swagger.io/api/v3",
    "contact": {
      "name": "John Doe",
      "email": "apiteam@swagger.io",
      "url": "https://petstore3.swagger.io"
    },
    "license": {
      "name": "Apache 2.0",
      "url": "http://www.apache.org/licenses/LICENSE-2.0.html"
    },
    "termsOfService": "http://swagger.io/terms/",
    "tags": [
      "tag1",
      "tag2"
    ],
    "diagnosticLogs": {

      "samplingPercentage": 50,
      "alwaysLogErrors": true,
      "logClientIp": true,
      "verbosity": "error",
      "operationNameFormat": "Url",

      "frontendRequests": {
        "headersToLog": ["content-type", "accept", "origin"],
        "bodyBytes": "32"
      },

      "frontendResponse": {
        "headersToLog": ["content-type", "accept", "origin"],
        "bodyBytes": "32",
        "dataMasking": {
          "headers": {
            "mode": "Mask",
            "value": "content-type"
          },
          "queryParams": {
            "mode": "Mask",
            "value": "accept"
          }
        }
      },

      "backendRequest": {
        "headersToLog": ["content-type", "accept", "origin"],
        "bodyBytes": "32",
        "dataMasking": {
          "queryParams": {
            "mode": "Hide",
            "value": "origin"
          }
        }
      },

      "backendResponse": {
        "headersToLog": ["content-type", "accept", "origin"],
        "bodyBytes": "32"
      }
    }
  }
}
```

</details>

<details>
<summary>Default values</summary>

The table below shows default values for properties that are not set. If a property isn't listed in the table below, the default value is `null`.

| Property | Default value |
| -------- | ------------- |
| `apiRevision` | `1` |
| `subscriptionRequired` | `true` |
| `protocols` | `["https"]` |

</details>

<details>
<summary>Default values for diagnosticLogs</summary>

The table below shows default values for properties that aren't explicitly set under `diagnosticLogs`. If a property isn't listed in the table below, the default value is `null`.

| Property | Default value |
| -------- | ------------- |
| `samplingPercentage` | `100` |
| `alwaysLogErrors` | `false` |
| `logClientIp` | `true` |
| `verbosity` | `information` |
| `correlationProtocol` | `Legacy` |
| `operationNameFormat` | `Name` |

</details>

<details>
<summary>Important information about apiInformation.json</summary>

* Markdown and HTML are supported in the `description` field.
* Use `\n` as a line break in the `description` field.
* `path` is typically required. If you wish to publish an API without a path/API URL suffix, set the `allow_api_without_path` variable to `true` in the module. By default, it is set to `false`.
* If APIM is published through for example Azure Front Door, and are forced to use to HTTPS, the use of `http` under `protocols` will result in a failure.
* Changing the `apiRevision` will recreate the entire API. Therefore, it has no practical significance.
* Tags defined in `tags` must be created prior to or simultaneously when creating the API. Refer to the tag name (not display name). See [Tags](#tags) for more information.
* The API Version Set defined under `apiVersionSet` must be created prior to or simultaneously when creating the API. See [API Version Set](#api-version-sets) for more information.
* Logging all events can significantly impact the performance of APIM, depending on the number of requests. Therefore, be cautious when setting the `samplingPercentage` under `diagnosticLogs`. Refer to Microsoft's article on the topic for more information: [Performance implications and log sampling](https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-app-insights#performance-implications-and-log-sampling).

</details>

## `specification.json` / `specification.yaml`

The file is typically generated by the application and must adhere to the [OpenAPI specification](https://spec.openapis.org/oas/latest.html).

## `policy.xml`

<details>
<summary>Information about policy.xml (API)</summary>

Policies in Azure API Management can be assigned at different levels:
* Global
* Workspace
* Product
* API
* Operation

The level being addressed here is **API**.

Useful links:

* [Policies in Azure API Management](https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-policies)
* [API Management policy reference](https://learn.microsoft.com/en-us/azure/api-management/api-management-policies)
* [API Management policy samples](https://learn.microsoft.com/en-us/azure/api-management/policies/)

</details>

# API Operations

| Category | Path | File | Required / Optional | Description |
| -------- | ---- | ---- | ------------------- | ----------- |
| API Operations | `<artifacts folder>/apis/<API name>/operations/<API Operation Name>` | `operationInformation.json` | Depends (see below) | Metadata about the API Operation, such as display name, description, method, url template, etc. |
| API Operations | `<artifacts folder>/apis/<API name>/operations/<API Operation Name>` | `policy.xml` | Optional | Policy for this operation |

For each API Operation, a subfolder must be created as shown in the table above, where the name of the subfolder will be the name of the API operation.
If the operation already exists, only policy.xml is allowed - adding operationInformation.json will result in a failure.
If the operation does not exist yet, it will be created based on metatata in `operationInformation.json`, in which case `operationInformation.json` presense is required.

## `operationInformation.json`

<details>
<summary>Example</summary>

```json
{
    "_comment": "display_name and description are optional, the rest is mandatory, _comment is ignored",
    "display_name": "Catch All",
    "description": "Catch all GET routes for My API ",
    "method": "GET",
    "url_template": "/*"
}
```

</details>

<details>
<summary>Default values</summary>

The table below shows default values for properties that are not set. If a property isn't listed in the table below, the default value is `null`.

| Property | Default value |
| -------- | ------------- |
| `display_name` | `name of the operation` |
| `description` | `display_name of the operation` |

</details>

## `policy.xml`

<details>
<summary>Information about policy.xml (API Operation)</summary>

Policies in Azure API Management can be assigned at different levels:

* Global
* Workspace
* Product
* API
* Operation

The level being addressed here is **Operation**.

Useful links:

* [Policies in Azure API Management](https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-policies)
* [API Management policy reference](https://learn.microsoft.com/en-us/azure/api-management/api-management-policies)
* [API Management policy samples](https://learn.microsoft.com/en-us/azure/api-management/policies/)

</details>

# API Version Sets

| Category | Path | File | Required / Optional | Description |
| -------- | ---- | ---- | ------------------- | ----------- |
| API Version Sets | `<artifacts folder>/apiVersionSets/<api version set name>` | `apiVersionSetInformation.json` | Required | Information about each API Version Set. |

For each API Version Set, a subfolder must be created as shown in the table above, where the name of the subfolder will be the name of the API Version Set.

## `apiVersionSetInformation.json`

<details>
<summary>Example with minimum configuration</summary>

```json
{
  "properties": {
    "displayName": "Lorem ipsum",
    "versioningScheme": "Segment"
  }
}
```

</details>

<details>
<summary>Example with all configuration</summary>

```json
{
  "properties": {
    "displayName": "Lorem ipsum",
    "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
    "versioningScheme": "Query",
    "versionHeaderName": null,
    "versionQueryName": "version"
  }
}
```

</details>

<details>
<summary>Important information about apiVersionSetInformation.json</summary>

* [`versioningScheme`](https://learn.microsoft.com/en-us/azure/api-management/api-management-versions#versioning-schemes) can be configured with one of the following values:
  * Header
  * Query
  * Segment
* If `versioningScheme` is set to `Header`, `versionHeaderName` must be configured.
* If `versioningScheme` is set to `Query`, `versionQueryName` must be configured.

</details>

# Backends

| Category | Path | File | Required / Optional | Description |
| -------- | ---- | ---- | ------------------- | ----------- |
| Backends | `<artifacts folder>/backends/<backend name>` | `backendInformation.json` | Required | Information about each backend. |

For each backend, a subfolder must be created as shown in the table above, where the name of the subfolder will be the name of the backend.

## `backendInformation.json`

<details>
<summary>Example with minimum configuration</summary>

```json
{
  "properties": {
    "url": "https://app-example-prod.azurewebsites.net/api/v3"
  }
}
```

</details>

<details>
<summary>Example with all configuration</summary>

```json
{
  "properties": {
    "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
    "url": "https://app-example-prod.azurewebsites.net/api/v3",

    "validateCertificateChain": true,
    "validateCertificateName": true,

    "azureResourceManagerId": "https://management.azure.com/subscriptions/4cc5ebd5-f801-424c-8066-0d03fb4d90d7/resourceGroups/rg-example-prod/providers/Microsoft.Web/sites/func-example-prod",

    "credentials": {
      "headers": {
        "named-value-example": "{{name-of-named-value}}",
        "lorem-ipsum": "dolor-sit-amet"
      },
      "query": {
        "named-value-example": "{{name-of-named-value}}",
        "lorem-ipsum": "dolor-sit-amet"
      },
      "certificates": [
        "https://kv-example-prod.vault.azure.net/secrets/lorem-ipsum"
      ],
      "authorization": {
        "scheme": "Basic",
        "parameter": "username:password"
      }
    }
  }
}
```

</details>

<details>
<summary>Important information about backendInformation.json</summary>

* When referring to an Azure resource as a backend, use the `azureResourceManagerId` property to refer to the Azure resource. The format must be as shown in the example above.
* When `headers` or `query` need to refer to a named value, the name of the named value should be enclosed in double curly brackets `{{}}`, as shown in the example above.
* The named value being referred to must be created prior to or simultaneously with the creation of the backend. Refer to [Named values](#named-values) for more information.
* Certificates being referred to must be created prior to or simultaneously with the creation of the backend. Refer to [Certificates](#certificates) for more information.
* Only support for HTTP backends is included in the module, not SOAP (but possible).
* Support for backend proxies is not included in the module (but possible).
* Support for Service Fabric is not included in the module (but possible).

</details>

# Gateways

| Category | Path | File | Required / Optional | Description |
| -------- | ---- | ---- | ------------------- | ----------- |
| Products | `<artifacts folder>/gateways/<gateway name>` | `gatewayInformation.json` | Required | Information about each individual self-managed Gateway. |

For each Gateway, a subfolder must be created as shown in the table above, where the subfolder name will be the name of the Gateway.

## `gatewayInformation.json`

<details>
<summary>Example with minimum configuration</summary>

```json
{
    "properties": {
        "location" : {
            "name": "laptop"
        },
        "apis": [ "datalab-sdl" ]
    }
}
```

</details>

<details>
<summary>Example with all configuration</summary>

```json
{
    "_comment": [
        "Gateway information. Description and name are optional, the rest is not. Name should match the directory.",
        "APIs have to be created in the same configuration. ",
        "Name, api and location.name are mandatory. Location city, district and region are optional and are free form."
    ],
    "properties": {
        "name": "local-debug",
        "description": "Gateway for debugging on a local laptop",
        "location" : {
            "name": "laptop",
            "city": "Megapolis",
            "district": "Columbia",
            "region": "us-east-2"
        },
        "apis": [ "datalab-sdl" ]
    }
}
```

</details>

# Policy Fragments

| Category | Path | File | Required / Optional | Description |
| -------- | ---- | ---- | ------------------- | ----------- |
| PolicyFragments | `<artifacts folder>/gateways/<fragment name>` | `policyFragmentInformation.json` | Required | Information about each individual policy fragment. |
| PolicyFragments | `<artifacts folder>/gateways/<fragment name>` | `policy-fragement.xml` | Required | Policy Fragment body |

For each Policy Fragment, a subfolder must be created as shown in the table above, where the subfolder name will be the name of the Fragment.

## `policyFragmentInformation.json`

<details>
<summary>Example with minimum configuration</summary>

Fragment name is deducted from folder name. The actual Policy Fragment content in in the .xml file:

```json
{}
```

</details>

<details>
<summary>Example with all configuration</summary>

```json
{
    "_comment": "Name should match the directory.",
    "properties": {
        "description": "Select API backend from K8S deployed or local, based on named value",
        "name": "select-backend-dt"
    }
}
```

</details>

## `policy-fragement.xml`

<details>
<summary>Information about policy-fragement.xml</summary>

Policy Fragment is a unit of policy reuse in APIM.

Useful links:

* [APIM documentation on policy fragments](https://learn.microsoft.com/en-us/azure/api-management/policy-fragments)
* [API Management policy reference](https://learn.microsoft.com/en-us/azure/api-management/api-management-policies)
* [API Management policy samples](https://learn.microsoft.com/en-us/azure/api-management/policies/)

</details>

# Certificates

| Category | Path | File | Required / Optional | Description |
| -------- | ---- | ---- | ------------------- | ----------- |
| Certificates | `<artifacts folder>/certificates` | `certificatesInformation.json` | Required | Information about the certificates to be added. |

All the information should be provided in the file as shown in the table above.

## `certificatesInformation.json`

<details>
<summary>Example configuration</summary>

```json
{
  "certificates": [
    "https://kv-example-prod.vault.azure.net/secrets/lorem-ipsum",
    "https://kv-example-dev.vault.azure.net/secrets/dolor-sit"
  ]
}
```

</details>

<details>
<summary>Important information about certificatesInformation.json</summary>

* Each line in the list should reference a Key Vault certificate's secret ID.
* APIM's System Managed Identity must have the `Get` access to the secret in Key Vault. No other access is required.
* In most cases, we want to reference the secret ID _without_ the version number appended. This way, the certificate will be automatically updated when it is renewed in Key Vault.
* Refer to the secret without the trailing slash (i.e., without a forward slash at the end of the string).
* The certificate must be of type _application/x-pkcs12_.

</details>

# Groups

| Category | Path | File | Required / Optional | Description |
| -------- | ---- | ---- | ------------------- | ----------- |
| Groups   | `<artifacts folder>/groups` | `groupsInformation.json` | Required | Information about the groups to be added. |

All information should be entered into the file as shown in the table above.

## `groupsInformation.json`

<details>
<summary>Example configuration</summary>

```json
{
  "aad_groups": [
    "AzureAD-Group-01",
    "AzureAD-Group-02"
  ],
  "local_groups": [
    "Local-Group-on-APIM-01",
    "Local-Group-on-APIM-02"
  ]
}
```

</details>

<details>
<summary>Important information about groupsInformation.json</summary>

* Azure AD groups are added under `aad_groups`. The group must exist in Azure AD.
* Local groups on APIM are added under `local_groups`.

</details>

# Named Values

| Category | Path | File | Required / Optional | Description |
| -------- | ---- | ---- | ------------------- | ----------- |
| Named Values | `<artifacts folder>/namedValues/<named value name>` | `namedValueInformation.json` | Required | Information about each Named Value. |

For each Named Value, a subfolder must be created as shown in the table above, where the name of the subfolder will be the Named Value's name.

## `namedValueInformation.json`

<details>
<summary>Example with reference to a Key Vault secret</summary>

```json
{
  "properties": {
    "displayName": "lorem-ipsum",
    "keyVaultSecretId": "https://kv-example-prod.vault.azure.net/secrets/lorem-ipsum"
  }
}
```

</details>

<details>
<summary>Example with a value defined in the configuration file</summary>

```json
{
  "properties": {
    "displayName": "lorem-ipsum",
    "value": "dolor-sit"
  }
}
```

</details>

<details>
<summary>Example with tags defined</summary>

```json
{
  "properties": {
    "displayName": "lorem-ipsum",
    "value": "dolor-sit",
    "tags": [
      "tag1",
      "tag2"
    ]
  }
}
```

</details>

<details>
<summary>Important information about namedValueInformation.json</summary>

* If the value is a secret, use a reference to a Key Vault.
* APIM's System Managed Identity must have `Get` access to secrets in Key Vault. No other permissions are required.
* Display name may contain only letters, digits, periods, dash, and underscore.
* Named values are global for all APIs in an APIM instances. Be careful about name conflicts

</details>

# Products

| Category | Path | File | Required / Optional | Description |
| -------- | ---- | ---- | ------------------- | ----------- |
| Products | `<artifacts folder>/products/<product name>` | `productInformation.json` | Required | Information about each individual Product. |
| Products | `<artifacts folder>/products/<product name>` | `policy.xml`| Optional | Policy for the Product. |

For each Product, a subfolder must be created as shown in the table above, where the subfolder name will be the name of the Product.

## `productInformation.json`

<details>
<summary>Example with minimum configuration</summary>

```json
{
  "properties": {
    "displayName": "Lorem ipsum",
    "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
    "published": true,
    "subscriptionRequired": false,
    "approvalRequired": false
  }
}
```

</details>

<details>
<summary>Example with all configuration</summary>

```json
{
  "properties": {
    "displayName": "Lorem ipsum",
    "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
    "published": true,
    "subscriptionRequired": true,
    "approvalRequired": false,
    "subscriptionsLimit": 3,
    "terms": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut turpis velit, vehicula non fermentum elementum, elementum ac felis.",
    "apis": [
      "conference",
      "petstore"
    ],
    "groups": [
      "Developers",
      "AzureAD-Group-01",
      "Local-Group-on-APIM-01"
    ],
    "tags": [
      "tag1",
      "tag2"
    ]
  }
}
```

</details>

<details>
<summary>Important information about productInformation.json</summary>

* The API referenced must be created prior to or at the same time as the Product. See [APIs](#apis).
* The Groups referenced must be created prior to or at the same time as the Product. See [Groups](#groups).
* The Tags referenced must be created prior to or at the same time as the Product. See [Tags](#tags). Refer to the tag name (not the display name).
* The `subscriptionsLimit` can only be set when `subscriptionRequired` is set to `true`.
* The Terms property represents the Terms and Conditions for this Product, which developers must accept before they can begin the Subscription process.

</details>

## `policy.xml`

<details>
<summary>Information about policy.xml (Product)</summary>

Policies in Azure API Management can be assigned at different levels:
* Global
* Workspace
* Product
* API
* Operation

The level being addressed here is **Product**.

Useful links:
* [Policies in Azure API Management](https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-policies)
* [API Management policy reference](https://learn.microsoft.com/en-us/azure/api-management/api-management-policies)
* [API Management policy samples](https://learn.microsoft.com/en-us/azure/api-management/policies/)

</details>

# Tags

| Category | Path | File | Required / Optional | Description |
| -------- | ---- | ---- | ------------------ | ----------- |
| Tags | `<artifacts folder>/tags` | `tagsInformation.json` | Required | Information about tags to add. |

All information should be entered in the file as shown in the table above.

## `tagsInformation.json`

<details>
<summary>Example configuration</summary>

```json
{
  "tags": {
    "tag1": "Tag 1",
    "tag2": "Tag 2"
  }
}
```

</details>

<details>
<summary>Important information about tagsInformation.json</summary>

* Tags are added under the `tags` field in the JSON file.
* The `tags` field expects a `map` where the key is the tag name and the value is the display name.

</details>

# Users and Group Memberships

* **User Accounts**:
  * If enabled, users can register through the self-service sign-up in the Developer Portal.
  * Azure AD users who log in are automatically added upon their first login.
* **Group Memberships**:
  * Membership in local groups is managed outside of APIM APIOps.
  * Membership in Azure AD groups is managed in Azure AD.

# Other areas

Other areas in Azure API Management, such as workspaces and authorizations, are not yet supported in the module. Please open an issue or contribute through a pull request if needed.

If you any questions, feel free to ask through issues in GitHub.