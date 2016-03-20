
##### POST [/]
* accepts: 'fillable' data in your Model
* validation failure: Returns 403
* failure: Returns 500
~~~
{
  "data": {
    "type": "users",
    "attributes": {
      "name": "Ember Hamster",
      "email": "test@test.com"
    }
  }
}
~~~

##### GET [/id|/]
* failure: Returns 404


##### PATCH [/id]
* accepts: 'fillable' data in your Model.
* failure: Returns 500
~~~
{
  "data": {
    "type": "users",
    "attributes": {
      "name": "Ember Hamster Esq.",
    }
  }
}
~~~

##### DELETE [/id]
* failure: Returns 500
