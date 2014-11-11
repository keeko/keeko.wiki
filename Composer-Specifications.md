Extended Composer Specifications for the `extra` part. Everthing here is contained under the `extra.keeko` node. For each package: the name is also their namespace.

## keeko-app

root node: `extra.keeko.app`

- `title` - The title for the application
- `class` - The app's class (must extend `keeko\core\application\AbstractApplication`)

Example:

```json
{
	"extra" : {
		"keeko" : {
			"app" : {
				"title" : "Website",
				"class" : "\\keeko\\application\\website\\WebsiteApp"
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
- `class` - The fully qualified name to the module's class. A Common Practice is to use the last part of the package name in StudlyCase and add Module. E.g. packageName: `keeko/user` => class: `\keeko\user\UserModule`  (must extend `keeko\core\module\AbstractModule`)
- `default-action` - The module's default action
- `slug` - A unique slug for the module that is used in urls
- `actions` - A collection of all contained actions (see below for further details)
- `codegen` - Information for the code generator (see below)
- `api` - A [swagger specification](https://github.com/wordnik/swagger-spec/blob/master/versions/1.2.md)

Example:

```json
{
	"extra" : {
		"keeko" : {
			"module" : {
				"title" : "Users",
				"default-action" : "users",
				"class" : "\\keeko\\user\\UserModule",
				"slug": "users",
				"actions" : {},
				"codegen": {},
				"api": {}
			}
		}
	}
}
```

### Actions

Each action is represented as object. The key for that object also is the action's unique name.

- `key` - The action's unique name
- `title` - The action's title
- `class` - The action's class (must extend `keeko\core\action\AbstractAction`)
- `acl` - An array containing (`guest`, `user` or `admin`) to set default acls
- `response` - An object, mapping each response to a specific class  (must extend `keeko\core\action\AbstractResponse`)

Example:

```json
{
	"user-list" : {
		"title" : "List all users",
		"class": "\\keeko\\user\\action\\UserListAction",
		"acl": [],
		"response": {
			"<type>": "\\keeko\\user\\action\\UserList<Type>Response"
		}
	}
}
```

### Codegen

Filter or conversions for the code generator.

- `key` - the model for which these information are used
- `write` - for write operations
- `read` - for read operations
- `filter` - an array of fields which are muted from the (api) output
- `conversion` - a key-value map for conversion during write operations. They field with the given key is turned into the return of the given code for the value => `$password = function($v) {return password_hash($v, PASSWORD_BCRYPT)}` (`$v` is the original password) 

```json
{
	"user": {
		"read": {
			"filter": ["passwordRecoverCode", "passwordRecoverTime"]
		},
		"write": {
			"filter": ["passwordRecoverCode", "passwordRecoverTime"],
			"conversion": {
				"password" : "password_hash($v, PASSWORD_BCRYPT)"
			}
		}
	}
}
```