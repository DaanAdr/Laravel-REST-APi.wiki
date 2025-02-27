# Update User Model
In order to use authentication, you have to enable it in the `User`. This is done by adding the `HasApiToken` attribute to the model.
```php
class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable;

    ...
}
```

<br>

# Update routes

Then the routes need to be informed that they should use the sanctum middleware for authentication.

This can be added to the end of each route, like so:
```php
Route::get('/user', function (Request $request) {
    return $request->user();
})->middleware('auth:sanctum');
```

<br>

Or multiple routes can be added to a group that uses the middleware, like this:
```php
Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('/age_range', AgeRangeController::class);

    Route::apiResource('/movie', MovieController::class)->except(['update', 'show', 'destroy', 'index']);

    Route::apiResource('/actor', ActorController::class)->except(['update', 'show', 'destroy']);
});
```

<br>

# Update Controller/Requests
Now you can update the authorize function in your Request. If all users can access the function, the authorize function is not necessary and can be removed. 
```php
public function authorize(): bool
{
    return auth()->check();
}
```

<br>

The seperate authorize function is most likely intended to do role-based authorization. Unfortunately, there is no real elegant way to do this for GET endpoints. For these, auth logic will have to be added to the controller.
```php
public function index(): AnonymousResourceCollection
{
    // Check if the user has the necessary permissions
    if (auth()->user()->cannot('view-age-ranges')) {
        // Optionally, you can return a 403 Forbidden response
        abort(403, 'Unauthorized action.');
    }

    $age_ranges = AgeRange::all();
    return AgeRangeResource::collection($age_ranges);
}
```