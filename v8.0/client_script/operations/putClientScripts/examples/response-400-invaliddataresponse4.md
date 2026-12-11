INVALID_DATA error for invalid data in the name field

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data",
      "details": {
        "api_name": "name",
        "maximum_length": 30,
        "json_path": "$.client_scripts[*].name"
      },
      "status": "error"
    }
  ]
}
```
