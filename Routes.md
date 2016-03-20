I am using resource controllers so simply add your controller as a resource route in a group  that has the jsonapi enabled. I also enable the api middleware to enable throttling by default.

~~~
Route::group(['prefix' => 'api', 'middleware' => ['api','jsonapi']], function()
{
  Route::resource('user', 'Api\UserController');
});
~~~

Using Laravels [throttle middleware](https://laravel.com/docs/master/middleware#middleware-groups) you can adjust the throttle settings.