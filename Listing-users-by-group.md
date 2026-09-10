# Listing Users by Group

Use `wp_get_users_of_group()` to retrieve users assigned to a term:

```php
$users = wp_get_users_of_group(
    array(
        'taxonomy' => 'user-group',
        'term'     => 'editorial',
        'term_by'  => 'slug',
    )
);
```

See the [Developer API](Developer-API) for arguments, return values, membership
helpers, and complete examples.
