#Getting Started

## Custom Module

```text
-ROOT
--app
---namespace
----module
-----manifest.js
--modules.js
```

### manifest.js

```js
let c =  {
	module_name: 'namespace_module',
	version: '0.0.0.2',
	description: "My Namespace Module",
	require: { module: { some_other: '0.0.0.1' } },
};
export default c;
```

### modules.js

```js
let modulesEnabled = {
        ...
	namespace_module: {
		enabled: true,
	}
}

export default modulesEnabled;
```