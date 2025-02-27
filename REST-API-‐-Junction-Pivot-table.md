# Migration
First we need to instruct the database to create the junction table. For this we need to create a migration file, but not a model. To do so, simply run a command like this:
```
php artisan make:migration {migration file name} --create={table name}
```
For example
```
php artisan make:migration create_actor_movie_table --create=actor_movie
```

<br>

Then provide the migration file with the information it needs to set up the table
```php
public function up(): void
{
    Schema::create('actor_movie', function (Blueprint $table) {
        $table->id();
        $table->foreignIdFor(Movie::class)->constrained()->onDelete('cascade');
        $table->foreignIdFor(Actor::class)->constrained()->onDelete('restrict');
    });
}
```

<br>

# Models
```php
class Movie extends Model
{
    protected $fillable = ['name', 'age_range_id'];
    protected $hidden = ['created_at', 'updated_at', "age_range_id"];

    public function age_range(): BelongsTo
    {
        return $this->belongsTo(AgeRange::class);
    }

    public function actors(): BelongsToMany
    {
        return $this->belongsToMany(Actor::class, 'actor_movie');
    }
}
```

<br>

```php
class Actor extends Model
{
    protected $fillable = ['name'];
    protected $hidden = ['created_at', 'updated_at'];

    public function movies(): BelongsToMany
    {
        return $this->belongsToMany(Movie::class, 'actor_movie');
    }
}
```

<br>

# Controller
```php
public function index()
{
    return Movie::with('age_range')->with('actors')->get();
}
```