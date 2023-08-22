## WIP - Add a new WC page

#### Register a menu/submenu in PHP. We'll name it `Hello World`

```
wc_admin_register_page(
    array(
	'id'        => 'woocommerce-wccom-helloworld',
	'title'     => __('Hello World', 'wc-calyso-bridge'),
	'nav_args'  => array(
	    'title'  => __( 'Hello World', 'wc-calyso-bridge' ),
	),
	'path'=> '/hello-world',
	'position'  => 65,
	'icon'=>'dashicons-admin-plugins',
	'capability' => 'manage_options',
    )
);
```

#### Create `hello-world.tsx` in [src](https://github.com/Automattic/wc-calypso-bridge/tree/master/src) directory.

```
const HelloWorld = () => {
    return (
	<div>
	    <h1>Hello World</h1>
	</div>
    );
};
export default HelloWorld;
```

#### Register a new JS page for WC Core

1. Open [src/index.js](https://github.com/Automattic/wc-calypso-bridge/blob/master/src/index.js) 
2. Define a lazy load for HelloWorld component.     
```
const HelloWorld = lazy( () =>
	import( /* webpackChunkName: "helloworld" */ './helloworld.tsx' )
);
```
3. `woocommerce_admin_pages_list` hook callback. Append the following code snippet to register a React page.

```
pages.push( {
    container: HelloWorld,
    path: '/hello-world',
    breadcrumbs: [ 'Hello', 'World' ],
    navArgs: {
	id: 'hello-world',
    },
    capability: 'manage_woocommerce',
} );
```
4. Refresh wp-admin and test the changes.
