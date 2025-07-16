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
    Schema::create('artists', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->string('slug');
        $table->string('description');
        $table->timestamps();
    });
}
```

<br>

<br>

In the model, add a protected array name `$fillable`, that contains the fields I user to provide data for during a POST request. So if we use the example above, only the `name` property has to be declared in the `$fillable`.

```PHP
class Artist extends Model
{
    protected $fillable = ['name', 'slug', 'description'];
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
## Response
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
        'artist id' => $this->id,
        'artist name' => $this->name,
        'artist slug' => $this->slug,
        'artist description' => $this->description
    ];
}
```

<br>

## Request
When the user proved input, it should be validated. While this is something that can be done in the controller itself. It's more elegant to have a seperate file handle this. Furthermore, this will also automatically generate documentation with Scramble.
```
php artisan make:request {request name}
```

<br>

Then in the request file, you have to provide the properties the request should contains, as well as the validation logic for it. Furthermore, you can indicate here how the authentication should be handled. Though this is not strictly necessary, you can let the auth middleware handle it. This is more suited to role based authentication.
```php
class ArtistCreateRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'artist name' => 'required|string|max:50',
            'description' => 'required|string|max:225'
        ];
    }
}
```
Should you not want authorization, the authorize function should return false.

<br>

# Repository
## Interface
```
php artisan make:interface {interface name}
```

<br>

```PHP
interface IArtistRepositoryInterface
{
    public function create(array $data): Artist;

    public function all(): array;
}
```

<br>

## database repository
Create a repository that implements the interface
```
php artisan make:class {repository folder/repository name}
```

<br>

```PHP
class ArtistRepository implements IArtistRepositoryInterface
{
    public function create(array $data): Artist
    {
        return Artist::create($data);
    }

    public function all(): array
    {
        return Artist::all()->toArray();
    }
}
```

<br>

## Register repository
Open `App\Providers\AppServiceProvider.php` and add the following in the register method:

```PHP
public function register(): void
{
    $this->app->bind(IArtistRepositoryInterface::class. ArtistRepository::class);
}
```

<br>

# Business logic
Create a logic class
```
php artisan make:class {folder/class name}
```

<br>

Add a function for the upcoming controller to call that then performs business logic and makes the database requests.

```PHP
class ArtistLogic
{
    protected $ARTISTREPOSITORY;

    public function __construct(IArtistRepositoryInterface $artistRepository)
    {
        $this->ARTISTREPOSITORY = $artistRepository;
    }

    public function create(ArtistCreateRequest $request): ArtistResource
    {
        $name = $request->get('artist name');
        $data = [
            'name' => $name,
            'description' => $request->get('description'),
            'slug' => strtolower(str_replace(' ', '_', $name)),
        ];

        $artist = $this->ARTISTREPOSITORY->create($data);

        return new ArtistResource($artist);
    }

    public function all(): array
    {
        return $this->ARTISTREPOSITORY->all();
    }
}
```

<br>

# Controller
```
php artisan make:controller {controller name} --api
```

<br>

```PHP
class ArtistController extends Controller
{
    protected $ARTISTLOGIC;

    public function __construct(ArtistLogic $artistLogic) 
    {
        $this->ARTISTLOGIC = $artistLogic;
    }

    /**
     * Display a listing of the resource.
     */
    public function index()
    {
        return $this->ARTISTLOGIC->all();
    }

    /**
     * Store a newly created resource in storage.
     */
    public function store(ArtistCreateRequest $request)
    {
        return $this->ARTISTLOGIC->create($request);
    }
}
```

# Routing
Define the routing