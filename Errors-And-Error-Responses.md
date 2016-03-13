Exceptions thrown on the api routes will be generated from the ApiException class. 

Any exception thrown will be rendered into the jsonapi response.

If debugging is enabled and the exception is not thrown from the ApiException class then it will be rendered from the original Exception.

The following ApiExceptions are available:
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

