## Routing list `routes/web_routes.php`

Defining routes
```php
Route::set('signup', function () {
    UserController::createView('Users/SignupView');
});
```