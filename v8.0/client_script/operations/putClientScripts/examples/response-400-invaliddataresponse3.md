INVALID_DATA error for invalid data type in the name field

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data type",
      "details": {
        "api_name": "name",
        "expected_data_type": "text",
        "json_path": "$.client_scripts[*].name"
      },
      "status": "error"
    }
  ]
}
```
