
##### POST [/]
* accepts: 'fillable' data in your Model
* validation failure: Returns 403
* failure: Returns 500

~~~
POST /api/users HTTP/1.1
Content-Type: application/vnd.api+json
Accept: application/vnd.api+json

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
PATCH /api/user/1 HTTP/1.1
Content-Type: application/vnd.api+json
Accept: application/vnd.api+json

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
