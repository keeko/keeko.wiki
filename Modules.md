About modules in keeko.

## Identification

Modules should be identified via a unique name. How could this name be constructed to avoid name conclusions. The popular becoming vendor/name scheme? How to assure a unique vendor name, that serves as namespace for a vendor?

### Solution 1
A central service just for that, e.g. Keeko website? On module installation the vendor is checked its validity, so people cannot install modules into other namespaces? This sounds like to much overheard for developers...

### Solution 2
Use composer. Publish modules there. See last section 'Development'.

## Discovery, Installation, Updates from inside a Keeko installation

This is what it needs to discover, install and update public modules.

### Discovery

* A central place (like packagist) to discover modules by searching on several criteria. Can be a central place on the keeko website and inside a keeko installation, maybe connect them
* Multiple of that places should be made available. Like the pear channels or the apt sources. From inside a keeko installation these places can be entered and queried from one interface

### Installation

* Right after a search (see above) an install button indicates an installation. This button will be greyed out if certain requirements are not matched, list them (common way).
* If authors don't want to commit their modules to such places, they can offer them in two ways:
  1. Offer them as a repository, primarily git will be supported, each tag represents a version. Keeko administrators can install that module by entering the public repository url
  2. Offer modules as archives (zip or tar). Keeko administrators can install them by uploading an archive file or entering an url to an archive file.


### Updates

* Whenever an admin logs into the keeko admin, these places are queried for new versions and the admin are shown updates for all affected modules that can be intalled with just one click.

## Development

Modules are loaded by the keeko core and thus live on the keeko core. For developing a module this means it needs references to the keeko core and probably to other modules it depends on. This can be easily handled by eclipse. Check out projects into eclipse and make your module project depend on these. Does not work for everybody:
- Not everybody is using eclipse
- What about CI and Tests, e.g. testing your module on travis-ci?

Keeko core can be included via composer. So it's available for tests. What about dependent modules? They must be available as composer projects as well? 

## Private Modules
Private Modules can occur, e.g. when a company wants to sell customized modules. The access to these private modules occurs in some restricted way. At best this integrates with the ideas outlined above. So people who bought a module from somewhere still benefit from the keeko update process. As long as they have a license to these version, should be handled in the restriction to modules. Publishing private modules on composer? Doesn't work.