Create a second database that is used only for running tests. If you're using Docker to host your databases, this will look something likes this:
``` yml
name: Laravel REST API

services:
    project-database:
        container_name: moviesDB
        image: mariadb:latest
        environment:
            MYSQL_ROOT_PASSWORD: password
            MYSQL_DATABASE: moviesDB
            MYSQL_USER: root
            MYSQL_PASSWORD:
        volumes:
            - ./mariadb-data:/var/lib/mysql
        ports:
            - "3306:3306"
    
    test-database:
        container_name: testDB
        image: mariadb:latest
        environment:
            MYSQL_ROOT_PASSWORD: password
            MYSQL_DATABASE: testDB
            MYSQL_USER: root
            MYSQL_PASSWORD:
        ports:
            - "3366:3306"
```

<br>

Then create a new `.env` file specifically for the testing environment. This file should be called `.env.testing`, and contain the information to connect to your test database.

<br>

Now you can run the command below to generate a new test. Do make sure that the name of the class ends with the word `Test`.
```
php artisan make:test {ControllerTest}
```

<br>

All that is left is to write the tests themselves. Below are a few examples. Do make sure that the names of the test functions start with the word `test`. Furthermore, you'll want to `use RefreshDatabase`. This removes all data after each test. But the ID's do keep incrementing, so you can't rely of hardcoded ID's.

# Index
```php
public function test_index_returns_all_age_ranges()
{
    // Arrange
    $age_range_prop = 'age_range';
    $age_range_one = AgeRange::create([$age_range_prop => '5-8']);
    $age_range_two = AgeRange::create([$age_range_prop => '9-13']);

    // Act
    $response = $this->get('/api/v1/age_range');
    $responseContent = json_decode($response->getContent(), true);

    // Assert
    $response->assertStatus(200);
    $this->assertCount(2, $responseContent);
    $this->assertEquals($age_range_one[$age_range_prop], $responseContent[0][$age_range_prop]);
    $this->assertEquals($age_range_two[$age_range_prop], $responseContent[1][$age_range_prop]);
}
```

<br>

# Store
```php
public function test_store_creates_new_age_range()
{
    // Arrange
    $age_range_prop = 'age_range';
    $data = [$age_range_prop => '10-20'];

    // Act
    $response = $this->postJson('/api/v1/age_range', $data);
    $responseContent = json_decode($response->getContent(), true);

    // Assert
    $response->assertStatus(201)
                ->assertJsonStructure(['id', $age_range_prop]);

    $this->assertEquals($data[$age_range_prop], $responseContent[$age_range_prop]);

    $this->assertDatabaseHas('age_ranges', $data);
}
```

<br>

# Update
```php
public function test_update_age_range_returns_200_ok()
{
    // Arrange
    $age_range_prop = 'age_range';
    $age_range = AgeRange::create([$age_range_prop => '99+']);

    $id_to_update = $age_range->id;     // Pick the ID of the newly created item, as RefreshDatabase doesn't reset the auto-increment
    $new_data = [$age_range_prop => '66+'];

    // Act
    $response = $this->patchJson("api/v1/age_range/$id_to_update", $new_data);
    $responseContent = $response->getContent();
    $responseBool = filter_var($responseContent, FILTER_VALIDATE_BOOLEAN);
    // Assert
    $response->assertStatus(200);
    $this->assertTrue($responseBool);
    $this->assertDatabaseHas("age_ranges", $new_data);
}
```

<br>

# Destroy
```php
public function test_destroy_removes_age_range_from_database()
{
    // Arrange
    $age_range_prop = 'age_range';
    $age_range_one = [$age_range_prop => '5-8'];
    $age_range = AgeRange::create($age_range_one);
    AgeRange::create([$age_range_prop => '9-13']);
    $id_to_delete = $age_range->id;     // Pick the ID of the newly created item, as RefreshDatabase doesn't reset the auto-increment

    // Act
    $response = $this->delete("/api/v1/age_range/$id_to_delete");
    $responseContent = $response->getContent();
    $responseBool = filter_var($responseContent, FILTER_VALIDATE_BOOLEAN);

    // Assert
    $response->assertStatus(200);
    $this->assertDatabaseMissing('age_ranges', $age_range_one);
    $this->assertTrue($responseBool);
}
```