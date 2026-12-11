INVALID_DATA error when the name field contains invalid data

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
