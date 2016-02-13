Layout files are ".js" files with single exported JS object containing layout updates.

## Layout updates: Reusable & Routed

Layout updates contain layout directives. There are 2 main types of layout updates:

* routed layout updates typically named with leading "/" . These layout updates correspond to controller actions.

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

* reusable layout updates, without leading "/". These are used by other layout updates via include directive.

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
layoutUpdate: [
	{ root: 'rootview' },  // all views must to be declared in manifest to be used in layouts. This will search for template file in MODULE_ROOT_DIR/views/rootview.js
	........

],
```

Can be set dynamically with:
 
```javascript
let layout = await Class.i('awy_core_model_layout');
// assign the root view
l.rootView = 'rootViewName';
```

## Include directive

Used to include reusable layout updates in other layout updates.

```javascript
layoutUpdate: [
        ........
	{ include: 'base' },  // Apply "base" layout in layoutUpdate. "base" update must be declared to be included.
	........
],
```

## Hook directive

Used to define layout containers for group of views. Typically they are declared in layout files and used in template files. 

```javascript
// layout.js
layoutUpdate: [
        ........
	{ hook: 'header', views: 'added_view' },  // append new custom view to header
	{ hook: 'header', views: ['added_view', 'added_view1'] },  // append few custom views to header
        { hook: 'header', clear: 'old_view', views: 'new_view' },  // replace "old_view" view with custom view in header
        { hook: 'header', clear: 'ALL', views: 'new_view' },  // replace everything view with custom view in header
        { hook: 'header', clear: ['old_view', 'old_view1'] },  // remove few old views from header
	........
],
```

```javascript
// template.js
let str = `
......
<div class="header" data-hook="header"></div>
......
`;
export default str;
```

 