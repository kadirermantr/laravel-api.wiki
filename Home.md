Welcome to the laravel-api wiki!

Here you can learn how to use [laravel-api](https://github.com/kadirermantr/laravel-api) project.


## Usage

Every request runs from functions in [Controller](https://github.com/kadirermantr/laravel-api/blob/master/app/Http/Controllers/Controller.php) class.

You don't need to do anything extra if you follow the steps below.

* This project adopts the Laravel naming conventions
    * The model class name should be: `User`
    * The controller class name should be: `UserController`
    * The request class name should be: `UserRequest`

* For a table without timestamps, you should add the following code to the model class
    * `public $timestamps = false;`


## To-Do List

- [x] Add new functions
- [x] Create postman collections
- [x] Create wiki page
- [ ] Build request system
- [ ] Build exception system
- [ ] Get feedbacks


## Resources

- [Laravel Documentation](https://laravel.com/docs/)
- [Laravel API Tutorial](https://www.codewolfy.com/blog/laravel-simple-restful-api-tutorial)
- [Laravel Naming Conventions](https://webdevetc.com/blog/laravel-naming-conventions/)
