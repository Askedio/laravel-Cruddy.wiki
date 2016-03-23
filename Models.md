I use Models to define almost every aspect of the API. The idea is to enable the API on existing models, so use the ones you've already created - I'll use the default User one for example.


#### [required] Add the Traits
~~~
class User extends Authenticatable
{
   
    use \Askedio\Laravel5ApiController\Traits\ModelTrait;
    use \Askedio\Laravel5ApiController\Traits\SearchableTrait;
    ...
~~~

#### [optional] Add the validation rules
~~~
    protected $rules = [
      'update' => [
         ...
      ],
      'create' => [
         ...
      ],
    ];
~~~

#### [optional] Add search rules defined from https://github.com/jarektkaczyk/eloquence/wiki/Builder-searchable-and-more
~~~
    protected $searchable = [
        'columns' => [
            'users.name' => 10,
            'users.email' => 5,
        ],
    ];
~~~

#### [optional] Add the $primaryKey
~~~
    protected $primaryKey = 'id';
~~~

#### [optional] Transform data
~~~
    public function transform(User $user) {
        return [
            'name' => $user->name,
            'email' => $user->email,
        ];
    }
~~~

#### [optional] Relations are enabled with the ?include=table url variable.
~~~
    protected $includes = [
        \Askedio\Tests\App\Profiles::class,
    ];
~~~


<br />
<br />

# Complete Example
~~~
<?php

namespace App;

use Illuminate\Foundation\Auth\User as Authenticatable;

class User extends Authenticatable
{

    use \Askedio\Laravel5ApiController\Traits\ApiTrait;
    use \Askedio\Laravel5ApiController\Traits\SearchableTrait;
 
    protected $primaryKey = 'id';

    protected $fillable = [
        'name', 'email', 'password',
    ];

    protected $hidden = [
        'password', 'remember_token',
    ];

    protected $rules = [
      'update' => [
        'email' => 'email|unique:users,email',
      ],
      'create' => [
        'email' => 'email|required|unique:users,email',
      ],
    ];

    protected $searchable = [
        'columns' => [
            'users.name' => 10,
            'users.email' => 5,
        ],
    ];

    public function transform(User $user) {
        return [
            'id' => $user->id,
            'name' => $user->name,
            'email' => $user->email,
        ];
    }

    protected $includes = [
    ];

}
~~~