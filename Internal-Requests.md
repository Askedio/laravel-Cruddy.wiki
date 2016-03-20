Here is an example on how-to fetch the index results and return them - in between you could do something with them.

### Example
~~~
  Route::get('/direct', function () {

      $apiController = new \Askedio\Laravel5ApiController\Helpers\ApiController(new \App\User());

      /** $data is a LengthAwarePaginator or a Models object, do what you will with it. */
      $data   = $apiController->index();


      /** If you don't want to transform you can build your own results. */
      $results = (new \Askedio\Laravel5ApiController\Transformers\ApiTransformer())->transform($data);

      return response()->jsonapi(200, $results);

  });
~~~

<br/>
<br/>

### Details
Create a new ApiController to help generate the data for us, this enables some of the features available in the API but is not required. 
~~~
      $apiController = new \Askedio\Laravel5ApiController\Helpers\ApiController(new \App\User());
~~~

Call one of the REST functions to get the resuts.
~~~
      /** $data is a LengthAwarePaginator or a Models object, do what you will with it. */
      $data   = $apiController->index();
~~~

Now build the results. If you want to use all of the Apis features send it to the ApiTransformer, if not build your own results.
~~~
      /** If you don't want to transform you can build your own results. */
      $results = (new \Askedio\Laravel5ApiController\Transformers\ApiTransformer())->transform($data);
~~~

Return the results with the jsonapi response.
~~~
     return response()->jsonapi(200, $results);
~~~
