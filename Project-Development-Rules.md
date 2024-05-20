## Programming Rules in the Laravel Project

### Naming Conventions
- The name of any class should be in PascalCase.
- Variable and function names should be in camelCase.
- Descriptive names should be used for variables and functions/methods.
- All code must be written in English.

### Function Rules
- All methods and functions must explicitly indicate the return data type and parameters data types.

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
- The names of the controllers must be in plural.

### Utils Folder
- Functionalities not directly associated with a controller's responsibility should be placed in the `app/Utils` folder.
- Each functionality should be implemented as an independent class in a separate file.
- Classes in the `Utils` folder should be highly cohesive and have a single responsibility.
- Use descriptive file and class names that clearly reflect the purpose of the functionality.
- Document each class and method using PHPDoc comments to explain its purpose and usage.

### Form Requests
- All form validation logic must be encapsulated in Form Request classes located in the `app/Http/Requests` directory.
- Each Form Request class should be named according to the following convention: `ActionEntityRequest`, where:
  - `Action` represents the action being performed (e.g., `Create`, `Update`, `Delete`).
  - `Entity` represents the entity or resource being validated (e.g., `Post`, `User`).
  - For example, for a form used to create a post, the corresponding Form Request class should be named `CreatePostRequest`.
- Each Form Request class should contain only the validation rules and logic specific to its corresponding action.

### Views
- All views must be developed in Blade.
- All the user views must inherit from the template `layouts/app.blade.php`.
- Reusable HTML components should be located in the `partials` folder.
- All objects received in views must have their attributes accessed through their corresponding getters and setters.
- All styling in the views must be implemented using Tailwind.
- Style sheets and Javascript files must be in their corresponding folfer in public , and import in layouts/app.blade.php.

### Laravel Localization Rule
- Store all static text displayed in views in language files (`lang`) instead of hardcoding them in controllers or views. These files are located in the `resources/lang/en/messages.php` in case of English Language or `resources/lang/es/messages.php` directory.
- Ensure language keys are descriptive and meaningful, reflecting the purpose or content of the text they represent. This facilitates easy identification and management of language strings.
- In blade templates, reference language keys using the `__()` helper function instead of plain text. This allows for centralized management of translations and simplifies the localization process.
- All lang keys must be with this format : `description_entity_view`. For example, `welcome_product_index`.

### Models
- All models must have a comment explaining all the attributes it contains.
- Implement getters and setters for all model attributes.
- Instead of using Laravel's mutators and accessors for accessing and modifying model attributes, traditional getter and setter methods should be implemented.
- All database queries must be performed using Eloquent ORM.

### Documentation Practices
- Use PHPDoc comments to document functions, methods, classes, and other elements of the codebase within the `app/Utils` folder.
- Follow the PHPDoc format for documenting parameters, return values, exceptions, etc.
- Ensure that PHPDoc comments are clear, descriptive, and kept up-to-date as the code evolves.

### API Rules

- All controllers created for the API must be located in the `App\Http\Controllers\Api` directory.
- The name of each API controller should follow the convention: `EntityApiController`, where `Entity` represents the resource provided by the API. For example, a controller managing products should be named `ProductApiController`.
- Methods in API controllers should only return JSON responses.
- Use the following syntax to return a JSON response from a method:

  ```php
  return response()->json($data, 200);

- All routes for the API should be defined in the routes/api.php file. Follow the existing route rules as specified in the Routes section of this documentation.
- If the Api need a Resource, this one should be located in the `App\Http\Resources` directory.
- The name of each resource should follow the convention: `EntityCollection`, where Entity represents the resource being transformed. For example, a resource for products should be named `ProductResource`.
- Each resource class should define a `toArray` method to specify how the resource should be transformed.

### Consuming External APIs

- When consuming external APIs, use the Guzzle HTTP client (`GuzzleHttp\Client`) to make HTTP requests.
- Encapsulate API calls in service classes located in the `App\Services` directory. This helps maintain a clear separation of concerns and keeps your controllers clean.
- Each service class should be named according to the following convention: `EntityService`, where `Entity` represents the resource being accessed via the external API. For example, a service class for consuming a weather API should be named `WeatherService`.