## Programming Rules in the Laravel Project

### Naming Conventions
- The name of any class should be in PascalCase.
- Variable and function names should be in camelCase.
- Descriptive names should be used for variables and functions/methods.
- All code must be written in English.

### Method and Function Rules
- All methods and functions must explicitly indicate the return data type.

### Routes
- Use string based reference for communication of routes with controllers.
- Every route must be associated with a controller.
- Routes should not contain additional logic.

### Controllers
- Methods in controllers should be directly associated with the controller, not with another entity in the application.
- Controller methods should only receive the request, request information from models if necessary, and return a view.
- Additional logic should not be included in controller methods.
- All data sent to a view must be passed as an associative array called `$viewData`.
- CRUD methods in controllers must follow the naming convention:
  - **Create**: `create` - Method to display the creation form.
  - **Store**: `store` - Method to process the creation form and save the data to the database.
  - **Show**: `show` - Method to display a specific resource.
  - **Edit**: `edit` - Method to display the edit form of a resource.
  - **Update**: `update` - Method to process the edit form and update the data in the database.
  - **Destroy**: `destroy` - Method to delete a specific resource from the database.

### Views
- All views must be developed in Blade.
- All views must inherit from the template `layouts/app.blade.php`.
- Reusable HTML components should be located in the `partials` folder.
- All objects received in views must have their attributes accessed through their corresponding getters and setters.
- All styling in the views must be implemented using Bootstrap.

### Models
- All models must have a comment explaining all the attributes it contains.
- Implement getters and setters for all model attributes.
- Instead of using Laravel's mutators and accessors for accessing and modifying model attributes, traditional getter and setter methods should be implemented.
- All database queries must be performed using Eloquent ORM.

### Documentation Practices
- Use PHPDoc comments to document functions, methods, classes, and other elements of the codebase.
- Follow the PHPDoc format for documenting parameters, return values, exceptions, etc.
- Ensure that PHPDoc comments are clear, descriptive, and kept up-to-date as the code evolves.

