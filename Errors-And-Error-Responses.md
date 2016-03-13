Exceptions thrown on your api routes will be generated from the ApiException class. You can access it with these built in exceptions:
~~~
Askedio\Laravel5ApiController\Exceptions\InvalidAttributeException
Askedio\Laravel5ApiController\Exceptions\BadRequestException
Askedio\Laravel5ApiController\Exceptions\UnsupportedMediaTypeException
Askedio\Laravel5ApiController\Exceptions\NotAcceptableException
~~~

Throw an exception.
~~~
$exception = new BadRequestException('invalid_include');
throw $exception->withDetails(...);
~~~

