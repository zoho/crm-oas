INVALID_DATA error where the invalid data type is provided for the name field

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data type",
      "details": {
        "api_name": "name",
        "expected_data_type": "text",
        "json_path": "$.client_scripts[*].event_info.name"
      },
      "status": "error"
    }
  ]
}
```
