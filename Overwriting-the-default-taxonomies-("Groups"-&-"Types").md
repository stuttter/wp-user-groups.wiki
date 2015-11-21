The default taxonomies ("Groups" and "Types") are registered in [includes/taxonomies.php](https://github.com/stuttter/wp-user-groups/blob/master/includes/taxonomies.php).

They are loaded through an action hook, in [includes/hooks.php](https://github.com/stuttter/wp-user-groups/blob/master/includes/hooks.php):

    // Register the default taxonomies
    add_action( 'init', 'wp_register_default_user_group_taxonomy' );
    add_action( 'init', 'wp_register_default_user_type_taxonomy'  );

To override any of those taxonomies, see the following example (which prevents the creation of "Types"):

    add_action( 'init' , 'myprefix_remove_stuff', 0 );
    function myprefix_remove_stuff() {
        remove_action( 'init', 'wp_register_default_user_type_taxonomy' );
    }

This custom code can be placed into the `functions.php` file of your theme or child-theme, or included in a functionality plugin.