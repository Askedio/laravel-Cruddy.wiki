### Routes: app/Http/routes.php
Create a prefixed group for your api and assign the api and jsonapi middlewares.
~~~
Route::group(['prefix' => 'api', 'middleware' => ['api', 'jsonapi']], function()
{
  Route::resource('admin/user', 'Api\UserController');
});
~~~
* Provides configurable strict mode to do Accept and Content-type matching.
* Provides [Version Control](https://github.com/Askedio/laravel-Cruddy/wiki/Version-Control)
