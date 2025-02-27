Laravel uses `.env` files to hold environment variables. However, you can't just retrieve the values from this file. Instead you have to add a key in a configuration file in order to retrieve the contents of the `.env` file.

So in an `.env` file like this

```
APP_NAME=Airco_backend
```

This then has to be referenced in a configuration file, like this

```
'name' => env('APP_NAME', 'Laravel')
```

With the second string being a default value in case no environment variable was found. These files can be found in the folder `./config/`. Though it is also possible to create a custom configuration file here.

Then the configuration cache has to be updated. This can be done with the following command
```
php artisan config:cache
```
Though if you want to be extra sure, you can always clear the cache first.
```
php artisan config:clear
```

<br>

Then finally, the environment variable is accessible in the code. This can be done with the following command.

```
config('app.name')
```

`app` in this case stands for the configuration file that the key `name` can be found.