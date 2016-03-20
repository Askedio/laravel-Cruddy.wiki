### Model: app/User.php
Add the use statements to your Model to enable the Api and Search features.
~~~
class User extends Authenticatable
{

    use \Askedio\Laravel5ApiController\Traits\ModelTrait;
    use \Askedio\Laravel5ApiController\Traits\SearchableTrait;
    ...
~~~
You can set more details, like searching, includes, rules, primarykey and transform in the [Model Options](https://github.com/Askedio/laravel-Cruddy/wiki/Models).
