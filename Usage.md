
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

~~~
{
  "data": {
    "type": "users",
    "id": 58,
    "attributes": {
      "id": 58,
      "name": "Blue Hamster",
      "email": "ioio@asd.com"
    }
  },
  "links": {
    "self": "http://localhost:8000/api/admin/user/58"
  },
  "jsonapi": {
    "version": "1.0",
    "self": "v1"
  }
}
~~~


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

I return the GET data after the delete since No Content exceptions forced html content type.
~~~
HTTP/1.1 200 OK
Content-Type: application/vnd.api+json

{
  "data": {
    "type": "users",
    "id": 59,
    "attributes": {
      "id": 59,
      "name": "Ember Hamster kpok",
      "email": ""
    }
  },
  "links": {
    "self": "http://localhost:8000/api/admin/user/59"
  },
  "jsonapi": {
    "version": "1.0",
    "self": "v1"
  }
}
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
