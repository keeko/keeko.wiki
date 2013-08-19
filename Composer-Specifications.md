Extended Composer Specifications for the `extra` part. Everthing here is contained under the `extra.keeko` node.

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