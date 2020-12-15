In many instances Laravel app may not reflect what changes you have made. This occurs usually due to the application caching.

To resolve this these command can be used:

`php artisan cache:clear` 

`php artisan route:clear`

`php artisan config:clear`

`php artisan view:clear`