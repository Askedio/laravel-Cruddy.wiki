### Controller: app/Http/Controllers/Api/UserController.php
Create a custom controller for your API.
~~~
<?php

namespace App\Http\Controllers\Api;

use Illuminate\Routing\Controller as BaseController;

class UserController extends BaseController
{
    use \Askedio\Laravel5ApiController\Traits\ControllerTrait;
    public $modal = \App\User::class;

    /* Optional */
    public $version = 'v1';

}
~~~