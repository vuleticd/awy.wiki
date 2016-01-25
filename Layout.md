Layout files are ".js" files with single exported layout object containing layout directives.

## Reusable layout blocks vs. route layouts

There are 2 main types of layout directives:

* route layout typically named with leading "/" . These layouts correspond to controller actions.

```javascript
let layout =  {
	.....
	"/login": [
		{ include: 'base' },
		{ root: 'baseroot' },
		{ hook: 'main', views: 'login' }
	],
	......
}
export default layout;
```

* reusable blocks, without leading "/". These are used by route layouts via include directive.

```javascript
let layout =  {
	.....
	base: [
		{ root: 'root' },
		{ hook: 'header', views: 'admin/header' },
		{ view: 'head', do: [
			[ 'css' , 'css/normalize.css@awy_core', 'css/skeleton.css@awy_core'],
			[ 'css' , 'css/admin.css@awy_admin'],
		] }

	],
	......
}
export default layout;
```

## Root directive

Used to specify main view template. This is the template file initiated first when rendering. Usually defined in reusable block but possible to override in route layout scope.

```javascript
reusable: [
	{ root: 'rootview' },  // root view needs to be declared in manifest. will search for template file in MODULE_ROOT_DIR/views/rootview.js
	........

],
```

Can be set dynamically with:
 
```javascript
let layout = await Class.i('awy_core_model_layout');
// assign the root view
l.rootView = 'rootViewName';
```

 