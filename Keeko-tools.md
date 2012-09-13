Tools to help with development:

## Keeko Utilities
* Command Line Tools written in ... PHP?
* Tools with code generators for modules
  * Connect to database to give permissions for current developer?
* Build and Deploy functionality?

### Possible usage

Init a module structure (fork the stub module from github/keeko/stub-module) and create the manifest file
```
$> mkdir my-keeko-module
$> cd my-keeko-module/
$> keeko module init
```

Code generation (reads manifest file)
```
$> keeko module gen <template> <entity>
```

## Keeko Eclipse Tools

Implement the Keeko utilities as a PDT Extension with GUIs to support this effort and make it look like the PDE Tools.

### Resources

* [PDT-EG Google Group](https://groups.google.com/forum/?fromgroups=#!forum/pdt-extensions-platform)
* [PDT-EG @ github](https://github.com/pdt-eg)
