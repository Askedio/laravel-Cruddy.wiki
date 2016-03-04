You will need a controller for your API. I recommend App\Http\Controllers\Api

We're using the User model for our example so define the $modal as \App\User, or whatever model you are using.

Extend to this packages BaseController and your API will be ready to rock-n-roll.
~~~
<?php

namespace App\Http\Controllers\Api;

use Askedio\Laravel5ApiController\Helpers\ControllerHelper;
use Askedio\Laravel5ApiController\Http\Controllers\BaseController;
use Askedio\Laravel5ApiController\Helpers\ApiHelper;

class UserController extends BaseController
{
    public $modal = '\App\User';

}
~~~