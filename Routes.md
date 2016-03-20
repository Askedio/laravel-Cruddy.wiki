Since I am using resource routes your route file will be really tidy. Group your api routes with a prefix (or not) and add the api (and web, auth, throttle) middleware.

~~~
Route::group(['prefix' => 'api', 'middleware' => ['web','api']], function()
{
  Route::resource('user', 'Api\UserController');
});
~~~

I suggest throttling connections, Laravels [throttle middleware](https://laravel.com/docs/master/middleware#middleware-groups) does this for you.