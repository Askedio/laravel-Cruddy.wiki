Response are pretty simple.

## Wrapped in
~~~
// Errors:
['success' => false, 'errors' => []]

// No errors:
['success' => true, 'results' => []];
~~~

## Or aborted
Error 404 or 500.


# Examples
## PATCH
~~~
{"success":true,"results":{"id":5,"name":"William","email":"will@test.com","created_at":"2016-02-29 07
:15:49","updated_at":"2016-02-29 20:57:58"}}
~~~

## GET /
~~~
{"success":true,"results":{"total":4,"per_page":"10","current_page":1,"last_page":1,"next_page_url":null,"prev_page_url":null,"from":1,"to":4,"data":[{"id":5,"name":"William","email":"will@test.com","created_at":"2016-02-29 07:15:49","updated_at":"2016-02-29 20:57:58"},{"id":7,"name":"John Doeqq","email":"john@doe.com","created_at":"2016-02-29 15:32:07","updated_at":"2016-03-01 02:46:05"},{"id":29,"name":"ee","email":"ee","created_at":"2016-03-01 02:49:09","updated_at":"2016-03-01 02:49:09"},{"id":31,"name":"yu","email":"yu","created_at":"2016-03-03 05:18:20","updated_at":"2016-03-03 05:18:20"}]}}
~~~

# GET /id
~~~
{"success":true,"results":{"id":5,"name":"William","email":"will@test.com","created_at":"2016-02-29 07
:15:49","updated_at":"2016-02-29 20:57:58"}}
~~~

# POST
~~~
{"success":true,"results":{"name":"ytf","email":"fty","updated_at":"2016-03-03 06:09:10","created_at"
:"2016-03-03 06:09:10","id":32}}
~~~
## Errors
~~~
{"success":false,"errors":[{"field":"name","error":"The name field is required."}]}
~~~



