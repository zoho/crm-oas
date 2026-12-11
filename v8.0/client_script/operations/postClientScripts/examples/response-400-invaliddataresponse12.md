INVALID_DATA error when the name field has an incorrect data type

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
