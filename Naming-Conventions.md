Some Naming Conventions to apply throughout keeko and mostly, that tools are working properly.

## Models

Here are the cases, which should be applied on model names:

| Location | Case |
| -------- | ---- |
| Database | snake_case |
| Php Class | StudlyCase |
| API endpoint | kebap-case |
| Variable Name | camelCase |

## Package & Namespace

Composer packages are named `<vendor>/<name>`, which also becomes the namespaces of all your classes. Example:

| Location | Name |
| -------- | ---- |
| Package | `gossi/trixionary` |
| Namespace | `gossi\trixionary` |
| Module Class | `gossi\trixionary\TrixionaryModule` |

Package name can also contain a `keeko-` prefix and `-module` or `-app` suffix; `gossi/keeko-trixionary-module` would be an alternative name to the one above, resulting in the same namespace and class.

