# Middleware
I have added a [basic authentication middleware](https://laravel.com/docs/5.2/authentication#http-basic-authentication). `jsonapi.auth.basic`
~~~
Route::group(['prefix' => 'api', 'middleware' => ['api', 'jsonapi', 'jsonapi.auth.basic']], function () {
    Route::resource('user', 'Askedio\Tests\App\Http\Controllers\UserController');
});
~~~

# Controller
Adding `public $auth = true;` to your controller will enable the resources to be rendered from app()->user()->table() where table is the name of your models table. Your User Model will need to have the relations setup, hasMany and BelongsToMany have been tested.

The relations are required in the User Model. Search and other features are controlled on the Profile model.
~~~
<?php

namespace Askedio\Tests\App\Http\Controllers;

use Askedio\Laravel5ApiController\Traits\ControllerTrait;
use Illuminate\Routing\Controller;

class ProfileController extends Controller
{
    use ControllerTrait;

    public $model = \Askedio\Tests\App\Profiles::class;

    public $version = 'v1';

    public $auth = true;
}
~~~
# User Model
~~~
    public function profiles()
    {
        return $this->hasMany('Askedio\Tests\App\Profiles');
    }
~~~
# Routes
~~~
Route::group(['prefix' => 'api/me', 'middleware' => ['api', 'jsonapi', 'jsonapi.auth.basic']], function () {
    Route::resource('profile', 'Askedio\Tests\App\Http\Controllers\ProfileController');
});
~~~