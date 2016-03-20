GET input variables are validated, the follow fields are allowed. Unknown fields will throw an error according to jsonn api spec.

~~~
#Global
include:        [comma delim list] ie: include=profiles,addresses
fields:         [array=comma delim list] ie: fields[profile]=id,name

# Lists
page[number]:    [int]
page[limit]:     [int]
sort:            [-]field
search:          [string]
~~~