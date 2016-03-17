Version is controlled by the Accept header and the $version variable defined in your controller.

~~~
Accept: application/vnd.api.v1+json'
~~~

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

Then use your route to send people via version

~~~
Route::group(['prefix' => 'api/v1', 'middleware' => ['api', 'jsonapi']], function() {
  Route::resource('admin/user', 'Api\UserController');
});
~~~
