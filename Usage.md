
# POST [/]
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

# GET [/id|/]
* failure: Returns 404


# PATCH [/id]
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

# DELETE [/id]
* failure: Returns 404

~~~
DELETE /api/user/1
~~~

~~~
HTTP/1.1 200 OK
Content-Type: application/vnd.api+json
~~~




# Form Validation
Passing an invalid form element will return a 403 Forbidden response with details about what was wrong.

~~~
PATCH /api/user/1

{
  "data": {
    "type": "users",
    "attributes": {
      "email": "test"
    }
  }
}
~~~

Results in:
~~~
HTTP/1.1 403 Forbidden
Content-Type: application/vnd.api+json

{
  "errors": [
    {
      "source": {
        "pointer": "email"
      },
      "title": "Invalid Attribute",
      "detail": "The email must be a valid email address."
    }
  ],
  "jsonapi": {
    "version": "1.0",
    "self": "v1"
  }
}
~~~
