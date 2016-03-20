> More work to be done here.


Start a new helper with a new instance of the model, then you can access all its RESOURCE functions.

~~~
  Route::get('/direct', function () {
    $helper = new \Askedio\Laravel5ApiController\Helpers\ApiController(new \App\User());
    return $helper->index();
  });
~~~