It is important to note that all endpoints need to be prefixed with `/api`. This is because of the api middleware that Laravel comes with.

<br>

# Standalone routes
## Basic route
```PHP
Route::get('/status', function(){
    $base = config('app.url');
    return "The api is alive on $base:8000";
});
```

<br>

## Route with parameter
```PHP
Route::get('/v1/greeting/{name}', function(string $name){
    return "Thank you for using this api $name";
});
```

<br>

## Route with optional parameter
```PHP
Route::get('/user/{name?}', function (?string $name = 'John') { #John is the default value
    return $name;
});
```

<br>

## Route with request body
```PHP
Route::post('/user', function (Request $request) { #$request is the rew json in the body of the request
    return $request->user();
})
```

<br>

# Controller Routes
## Manual routes
```PHP
Route::get('/v1/artist', [ArtistController::class, 'index']);
Route::post('/v1/artist', [ArtistController::class, 'store']); # Magically passes along the request body
Route::get('/v1/artist/{id}', [ArtistController::class, 'show']); 
Route::put('/v1/artist/{id}', [ArtistController::class, 'update']);
Route::delete('/v1/artist/{id}', [ArtistController::class, 'destroy']);
```

<br>

## Resource routes
```PHP
Route::apiresource('/v1/artist', ArtistController::class);
```
Instead of `apiresource`, `resource` can be used. This creates two additional endpoints. Namely a `create` endpoint and an `edit` endpoint.

<br>

### Only flag
Create only the indicated endpoints for the resource controller.
```PHP
Route::resource('/v1/artist', ArtistController::class)->only('index', 'store');
```

<br>

### Except flag
Create all endpoints for the controller except that ones indicated.
```PHP
Route::resource('/v1/artist', ArtistController::class)->except('create', 'edit');
```

<br>

# Grouped routes example
```php
Route::prefix('/v1')->group(function () {
    // Group of routes that require authentication
    Route::middleware('auth:sanctum')->group(function () {
        Route::apiResource('/age_range', AgeRangeController::class);

        Route::apiResource('/movie', MovieController::class)->except(['update', 'show', 'destroy', 'index']);
    
        Route::apiResource('/actor', ActorController::class)->except(['update', 'show', 'destroy']);
    });

    // Routes that can be gotten without authentication
    Route::get('/movie', [MovieController::class, 'index']);
    
    Route::prefix('/user')->group(function () {
        Route::post('/register', [UserController::class, 'register']);
        Route::post('/login', [UserController::class, 'login']);
    });
});
```