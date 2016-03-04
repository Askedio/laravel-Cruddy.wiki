The default BaseController provides the default data for your Model. You may wish to extend the Controller options to join more data or provide more complex results.

My solution was to just access the helper functions used in the BaseController and adjust the results, then using the APIHelper I send back the correct response.
~~~
<?php

namespace App\Http\Controllers;

use Illuminate\Routing\Controller as Controller;
use Illuminate\Http\Request;

use Askedio\Laravel5ApiController\Helpers\ControllerHelper;
use Askedio\Laravel5ApiController\Http\Controllers\BaseController;
use Askedio\Laravel5ApiController\Helpers\ApiHelper;

class UserController extends BaseController
{
    public $modal = '\App\User';


    public function show($id)
    {
      $helper = new ControllerHelper(false, $this->modal);

      $_user  =  $helper->show($id);
      $_roles =  $_user->roles()->get();
      $_results = [
        'user' => $_user,
        'roles' => $_roles];

        return $_results
          ? ApiHelper::success($_results)
          : ApiHelper::throwException(404);

    }

}
~~~