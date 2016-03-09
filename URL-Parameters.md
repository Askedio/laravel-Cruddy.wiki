include and field support

http://localhost:8000/api/admin/user/47?include=profiles&fields[user]=name,id&fields[profiles]=id,phone

~~~
{
  "data": {
    "type": "user",
    "id": 47,
    "attributes": {
      "name": "uiiiww",
      "id": "id"
    }
  },
  "relationships": {
    "profiles": {
      "data": [
        {
          "id": 1,
          "type": "profiles"
        },
        {
          "id": 2,
          "type": "profiles"
        }
      ]
    }
  },
  "included": [
    {
      "type": "profiles",
      "id": 1,
      "attributes": {
        "id": "iii",
        "phone": "iii"
      }
    },
    {
      "type": "profiles",
      "id": 2,
      "attributes": {
        "id": "iii",
        "phone": "iii"
      }
    }
  ],
  "jsonapi": {
    "version": "1.0"
  }
}
~~~