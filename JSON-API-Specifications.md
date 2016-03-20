I am trying to support the json api specs as best as I can. I've reviewed the following specs and feel I am following them.


Supported:
* Content-type & Accept validation | [ref](http://jsonapi.org/format/#content-negotiation)
* GET input variables validation
* Responses | [ref](http://jsonapi.org/format/#document-resource-objects)
* Errors | [ref](http://jsonapi.org/format/#errors)
* Includes | [ref](http://jsonapi.org/format/#fetching-includes)
* Fieldsets | [ref](http://jsonapi.org/format/#fetching-sparse-fieldsets)
* Pagination | [ref](http://jsonapi.org/format/#fetching-pagination)
* Sorting | [ref](http://jsonapi.org/format/#fetching-sorting)
* Form Validation | [ref](http://jsonapi.org/examples/#error-objects-error-codes)
* Member Name Sanitation | [ref](http://jsonapi.org/format/#document-member-names)

## Not Supported:
* PUT: Use PATCH instead.
* Partial includes (or w/e they are), ?includes=users,profiles.addresses

## Strict Mode
The json api spec requires you to validate Accept and Content-type. This check is disabled by default, to help aid with new setup. I suggest enabling it and using Postman to do your querys (I provide a postman dump).


#### You can force Accept and Content-type matching by adding the following to your .env
~~~
JSONAPI_STRICT=true
