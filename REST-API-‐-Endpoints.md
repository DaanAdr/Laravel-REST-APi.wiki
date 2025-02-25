# Table of Contents
- [Install API middleware](#install-api-middleware)
- [Model and Migration](#model-and-migration)
- [Controller](#controller)
    - [CRUD Controller](#crud-controller)
        - [Index (GET all)](#index-get-all)
        - [Store (POST)](#store-post)
        - [Show (GET by)](#show-get-by)
        - [Update](#update)
        - [Destroy (DELETE)](#destroy-delete)
    - [Single Action Controller](#single-action-controller)
- [Routing](#routing)

<br>

# Install API middleware
Install API middleware with the command below.
```
php artisan install:api
```

<br>

# Model and Migration
Run the command below. This will generate boilerplate for a model and migration file.
```
php artisan make:model <modelname> --migration
```

<br>

Populate the migration file with the properties the table should have.

```PHP
public function up(): void
    {
        Schema::create('age_ranges', function (Blueprint $table) {
            $table->id();
            $table->string('age_range');
            $table->timestamps();
        });
    }
```

<br>

In the model, add a protected array name `$fillable`, that contains the fields I user to provide data for during a POST request. So if we use the example above, only the `name` property has to be declared in the `$fillable`.
```PHP
class AgeRange extends Model
{
    protected $fillable = ["age_range"];
    protected $hidden = ['created_at', 'updated_at']; // Hides these properties from view
}
```

<br>

Use the command below in order to migrate your changes to the database.
```
php artisan migrate
```

<br>

# Controller
## CRUD Controller
This is a controller that contains all basic CRUD functions. If you anticipate the methodes in your controller to contain a lot of business logic, it would be better to use [Single Action Controllers](#single-action-controller).

1. Run the command below to create a new controller.
```
php artisan make:controller {controller name} --api --model={modelname}
```

<br>

### Index (GET all)
```PHP
public function index(): Collection
{
    return AgeRange::all();
}
```

<br>

### Store (POST)
```PHP
public function store(Request $request)
{
    $request->validate([
        "age_range" => "required",
    ]);

    return AgeRange::create($request->all());
}
```

<br>

### Show (Get by)
```PHP
public function show(string $id)
{
    return AgeRange::findOrFail($id);
}
```

<br>

### Update
```PHP
public function update(Request $request, string $id)
{
    $request->validate([
        "age_range" => "required|regex:/^[\p{L}]+$/u",
    ]);

    $ageRange = $this->show($id);
    return $ageRange->update($request->all()); #Updates the entire record
}
```

<br>

### Destroy (DELETE)
```PHP
public function destroy(string $id)
{
    $ageRange = $this->show($id);

    return $ageRange->delete();
}
```

<br>

## Single Action Controller
If you anticipate the methodes in your controller to contain a lot of business logic, it is qise to use Single Action Controllers. These are controllers that are exclusively for a single API endpoint. And can be made by running the command below.
```
php artisan make:controller {controller name} --invokable
```

<br>

Then in the controller, you have to manually create the using statement for the model the controller is intended for.
```php
use App\Models\{Model};
```

<br>

Then you can populate the `_invoke` function with your logic.

<br>

# Routing
After the controller is populated, ensure you create routes for it so the functions can be called. For more information on this, view [Routing](https://github.com/DaanAdr/Laravel11-REST-APi/wiki/REST-API-%E2%80%90-Routing). 