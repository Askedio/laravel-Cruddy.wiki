We're using Modals to define validation rules, fillable and searchable data. You can also use the Model to modify the features like overriding update to do some special things, if you wanted a global setting for all controllers.

A modified User Model would look similar to:
~~~
<?php

namespace App;

use Illuminate\Foundation\Auth\User as Authenticatable;

class User extends Authenticatable
{

    use \Askedio\Laravel5ApiController\Traits\ApiTrait;
    use \Askedio\Laravel5ApiController\Traits\SearchableTrait;

    /**
     * The attributes that are mass assignable.
     *
     * @var array
     */
    protected $fillable = [
        'name', 'email', 'password',
    ];

    /**
     * The attributes excluded from the model's JSON form.
     *
     * @var array
     */
    protected $hidden = [
        'password', 'remember_token',
    ];

    protected $primaryKey = 'id';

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



}
~~~