Routes are simple, just like the defaults

~~~
Route::group(['prefix' => 'api', 'middleware' => ['web','api']], function()
{
  Route::resource('admin/user', 'App\Http\Controllers\Api\UserController');
});
~~~

Laravels [api middleware](https://laravel.com/docs/master/middleware#middleware-groups) does request throttling 