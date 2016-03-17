You will need a controller for your API. I recommend App\Http\Controllers\Api

We're using the User model for our example so define the $modal as \App\User, or whatever model you are using.

Extend to this packages BaseController and your API will be ready to rock-n-roll.
~~~
<?php

namespace App\Http\Controllers\Api;

use Illuminate\Routing\Controller as BaseController;

class UserController extends BaseController
{

    use \Askedio\Laravel5ApiController\Traits\ControllerTrait;

    /* Base Modal */
    public $model = \App\User::class;

    /* Optional */
    public $version = 'v1';

}
~~~