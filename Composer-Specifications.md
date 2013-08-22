Extended Composer Specifications for the `extra` part. Everthing here is contained under the `extra.keeko` node. For each package: the name is also their namespace.

## keeko-app

root node: `extra.keeko.app`

- `title` - The title for the application
- `router` - The name for the router to use, currently only 'module-action-router'
- `design` - The design to use, add it to dependencies as well

Example:

```json
{
	"extra" : {
		"keeko" : {
			"app" : {
				"title" : "Website",
				"router" : "module-action-router",
				"design" : "keeko/bootstrap-design"
			}
		}
	}
}
```


## keeko-design

root node: `extra.keeko.design`

- `title` - The title of the design
- `layouts` - Section to describe contained layouts
- `layouts[{key}]` - Unique name for your layout (used internally)
- `layouts[{key}].title` - Title for your layout (shown to end-users)
- `layouts[{key}].blocks` - Section for your contained blocks in that layout
- `layouts[{key}].blocks[{name}]` - A unique name across your layout for that block. These name is used in the twig template to position that particular block
- `layouts[{key}].blocks.{name}` - A title for your block (shown to end-users)

Example:

```json
{
	"extra" : {
		"keeko" : {
			"design" : {
				"title": "Bootstrap Design",
				"layouts" : {
					"main" : {
						"title" : "Default Layout",
						"blocks" : {
							"menu" : "Menu",
							"main" : "Main Content"
						}
					}
				}
			}
		}
	}
}
```

## keeko-module

root node: `extra.keeko.module`

- `title` - The module's title
- `class` - The fully qualified name to the module's class. A Common Practice is to use the last part of the package name in StudlyCase and add Module. E.g. packageName: `keeko/user` => class: `\keeko\user\UserModule`
- `defaultAction` - The module's default action
- `actions` - A collection of all contained actions (see below for further details)

Example:

```json
{
	"extra" : {
		"keeko" : {
			"module" : {
				"title" : "Keeko User Module",
				"defaultAction" : "users",
				"class" : "\\keeko\\user\\UserModule",
				"actions" : {}
			}
		}
	}
}
```

### Actions

Each action is represented as object. The key for that object also is the action's unique name.

- `key` - The action's unique name
- `title` - The action's title
- `description` - An explanation what that action does
- `api` - (boolean) whether or not, this action can be consumed via the api

Example:

```json
{
	"users" : {
		"title" : "List Users",
		"description" : "Lists all users",
		"api" : true
	}
}
```

Keeko searches for controllers and 'models' for each action at the following paths:

- Action: `%packageName%\actions\%action%Action`  
The bare action, returns only the model data e.g. `keeko\user\actions\UsersAction`
- Controller: `%packageName%\controller\%appType%\%action%Controller`  
The controller for each action, according to the type of the loaded app e.g. `keeko\user\controller\website\UsersController`

Notes:
- `%action%` the action key will be transformed into StudlyCase
- `%appType%` is a lowercase name, e.g. `website`, `webapp`
