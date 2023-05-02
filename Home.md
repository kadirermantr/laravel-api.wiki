Welcome to the laravel-api wiki!

Here you can learn how to use the project.

## Installation

1. `cp .env.example .env`
2. `composer install`
3. `./vendor/bin/sail up -d`
4. `./vendor/bin/sail artisan migrate --seed`


## Usage

Every request runs from functions in [Controller](https://github.com/kadirermantr/laravel-api/blob/master/app/Http/Controllers/Controller.php) class.

You don't need to do anything extra if you follow the steps below.

* Run `php artisan migrate`

* This project adopts the Laravel naming conventions
    * The model class name should be: `User`
    * The controller class name should be: `UserController`
    * The request class name should be: `UserRequest`

**Shortcut:** You can create controller and migration while creating a model file with this command.

    php artisan make:model Example -mc

* For a table without timestamps, you should add the following code to the model class
    * `public $timestamps = false;`


## Resources

- [Laravel Documentation](https://laravel.com/docs/)
- [Laravel API Tutorial](https://www.codewolfy.com/blog/laravel-simple-restful-api-tutorial)
- [Laravel Naming Conventions](https://webdevetc.com/blog/laravel-naming-conventions/)
