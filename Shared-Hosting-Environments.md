**WARNING**: This is not recommended for production environments. For a production level system, you should set the document root of the web host to the `/public` directory of the Laravel application.

### How to host this site in a shared environment
1. Set the environment variable `APP_SHARED_HOSTING` to true. Default is currently false.
2. Rename the `server.php` file in the root directory of the application to `index.php`
3. Copy the `.htaccess` file out of the public directory and paste it into the root directory of the application.
4. Add the following line to the `.htaccess` file in the root directory: 
> `RewriteRule ^([^/]+)/public/?(.*)$ /$1/$2 [R=301,L]`