# Migration
```php
public function up(): void
{
    Schema::create('movies', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->foreignIdFor(AgeRange::class)    // This creates a new foreign key column in your table that is intended to reference the id column of the age_ranges table
            ->constrained()                             // Applies the foreign key constraint to that column
            ->onDelete('restrict');             // Specifies what action should occur when the referenced record in the age_ranges table is deleted.
                                                            // 'cascade'    If an AgeRange is removed, all Movies that have that foreign key also get removed.
                                                            // 'set null'   If an AgeRange is removed, all Movies that have that foreign key will have that value changed to null. Property has to be set to nullable in this case.
                                                            // 'restrict`   Prevents an AgeRange from being removed if a Movie has it as foreign key.
        $table->timestamps();
    });
}

```

<br>

# Model
In the model you have to create a function to further define the relationship. Because the if of AgeRange if the foreign key in Movie, this means that AgeRange is the parent object. Therefore in this case, a Movie `BelongsTo` an AgeRange.
```php
class Movie extends Model
{
    protected $fillable = ['name', 'age_range_id'];
    protected $hidden = ['created_at', 'updated_at', "age_range_id"];

    public function age_range(): BelongsTo
    {
        return $this->belongsTo(AgeRange::class);
    }
}
```
If we established the relation in the AgeRange object instead, it would mean the AgeRange `HasOne` or `HasMany` Movie object(s).

<br>

# Controller
Lastly, in the controller we can define we want to include the related information. This has to be done before the function that creates the query, that's why it's in front of `get()`.
```php
public function index()
{
    return Movie::with('age_range')->get();
}
```