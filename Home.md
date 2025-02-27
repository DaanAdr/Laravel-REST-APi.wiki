# Simple explanation on how to set up a CRUD controller
1. Install the api middleware.
2. Make an Eloquence model and migration, and apply the migration to the database.
3. Make a resource to display to the user, so you don't expose the Eloquence model.
4. Make a request for the user to provide input, and validate this input. Furthermore, this also prevents exposing the Eloquence model.
5. Make the controller with the CRUD operations.
6. Add the routes in the api file in the routes folder.