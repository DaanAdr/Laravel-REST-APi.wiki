| Command                                                                 | Function                                   |
| ----------------------------------------------------------------------- | ------------------------------------------ |
| laravel new {name}                                                      | Create a new Laravel project               |
| composer install                                                        | Install all project dependencies           |
| php artisan serve                                                       | Start a development server for the project |

<br>

# Make commands
| Command                                                                 | Function                                   |
| ----------------------------------------------------------------------- | ------------------------------------------ |
| php artisan make:model {modelname} --migration                          | Make a model with migration                |
| php artisan make:controller {controller name} --api --model={modelname} | Make a controller with crud methods        |
| php artisan make:test                                                   | Make a Feature test file                   |
| php artisan make:test --unit                                            | Make a Unite test file                     |
<br>

# Migration commands

| Command                      | Function                         |
| ---------------------------- | -------------------------------- |
| php artisan migrate          | Apply migrations to the database |
| php artisan migrate:rollback | Undo previous migration          |

<br>

# Misc commands

| Command                  | Function                                 |
| ------------------------ | ---------------------------------------- |
| php artisan route:list   | Show a list of all routes                |
| ./vendor/bin/pint        | Runs pint, which fixes code style issues |
| php artisan config:cache | Chache the .env variables                |
| php artisan key:generate | Generate a encryption key                |
