Modules are self contained inside their folder _**app/NAMESPACE/MODULE_NAME**_.
Modules are defined by their **manifest.js** file, which must be on this location _**app/NAMESPACE/MODULE_NAME/manifest.js**_. 

Additionally, module install procedure will add the module trigger into available modules configuration file at _**app/modules.js**_. This files simply lists all available modules.

## Manifest.js

Manifest file contains single configuration object definition, exported with export default syntax. 
This is minimal content of manifest.js file:

```es6
let config =  {
	module_name: 'awy_install',
	version: '0.0.0.1',
}
export default config;
```

The object name is optional, above is equal to 

```es6
let myConfig =  {
	module_name: 'awy_install',
	version: '0.0.0.1',
}
export default myConfig ;
```
 
**module_name** is required and must reflect the _**NAMESPACE/MODULE_NAME**_ path inside the app folder.

### Additional manifest options:

**require**

Object, containing the module property with every required module and version.
```es6
require: { module: { awy_core: '0.0.0.1' } },
```

**load_after**

Array, containing all modules which should be loaded before this modules
OR
String = ALL, if module should be loaded after all modules in an sequence
```es6
load_after: ['awy_admin'], || 'ALL'
```

**override**

```es6
override: { class: [
		['awy_core_model_router','awy_install_model_router'],
	],
},
```

**description**

```es6
description: "Install sequence extension",
```

**default_config**

Object, containing module specific parts of global configuration
```es6
default_config: {
            db: {
                db: 'awy',
                implicit_migration: true,
            },
            'cookie/admin/lifetime': 900,  // Alternative syntax
            modules: {
                awy_install: {
                    theme: 'awy_admin_defaultTheme',
                    default_locale: 'en_US',
                },
            },
}
```