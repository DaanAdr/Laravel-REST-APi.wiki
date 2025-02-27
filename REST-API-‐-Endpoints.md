# Table of Contents
- [Install API middleware](#install-api-middleware)
- [Model and Migration](#model-and-migration)
- [Request and Response Types](#request-and-response-types)
    - [Response](#response)
    - [Request](#request)
- [Controller](#controller)
    - [CRUD Controller](#crud-controller)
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

# Request and Response Types
# Response
Sometimes you want to change how data is displayed to the user, or just want to hide the Eloquence models. In Laravel you can use a JsonResource for this. Use the command below to create one.

```
php artisan make:resouce {resource name}
```

<br>

Then in the resource file, you need to create an array of values you want to return.

```php
public function toArray(Request $request): array
{
    return [
        "id"=> $this->id,
        "age_range" => $this->age_range
    ];
}
```

<br>

# Request
When the user proved input, it should be validated. While this is something that can be done in the controller itself. It's more elegant to have a seperate file handle this. Furthermore, this will also automatically generate documentation with Scramble.
```
php artisan make:request
```

<br>

Then in the request file, you have to provide the properties the request should contains, as well as the validation logic for it. Furthermore, you can indicate here how the authentication should be handled.
```php
public function authorize(): bool
{
    return auth()->check();
}

public function rules(): array
{
    return [
        'age_range' => 'required|string|max:255'
    ];
}
```
Should you not want authorization, the authorize function should return false.

<br>

# Controller
## CRUD Controller
This is a controller that contains all basic CRUD functions. If you anticipate the methodes in your controller to contain a lot of business logic, it would be better to use [Single Action Controllers](#single-action-controller).

Run the command below to create a new controller.
```
php artisan make:controller {controller name} --api --model={modelname}
```

<br>

```php
public function index(): AnonymousResourceCollection
{
    $age_ranges = AgeRange::all();
    return AgeRangeResource::collection($age_ranges);
}

public function store(AgeRangeStoreAndPatchRequest $request): AgeRangeResource
{
    $age_range = AgeRange::create($request->validated());
    return new AgeRangeResource($age_range);
}

public function show(int $id): AgeRangeResource
{
    $age_range = AgeRange::findOrFail($id);
    return new AgeRangeResource($age_range);
}

public function update(int $id, AgeRangeStoreAndPatchRequest $request): bool
{
    $age_range = AgeRange::findOrFail($id);

    return $age_range->update($request->validated());
}

public function destroy(int $id): bool
{
    $age_range = AgeRange::findOrFail($id);

    return $age_range->delete() === true; // This is to ensure a boolean return type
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