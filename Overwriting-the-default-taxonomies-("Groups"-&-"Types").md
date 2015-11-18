The default taxonomies are registered in [includes/taxonomies.php](https://github.com/stuttter/wp-user-groups/blob/master/includes/taxonomies.php).

They are loaded through an action hook, in [includes/hooks.php](https://github.com/stuttter/wp-user-groups/blob/master/includes/hooks.php):

    // Register the default taxonomies
    add_action( 'init', 'wp_register_default_user_group_taxonomy' );
    add_action( 'init', 'wp_register_default_user_type_taxonomy'  );

To override any of those taxonomies ...