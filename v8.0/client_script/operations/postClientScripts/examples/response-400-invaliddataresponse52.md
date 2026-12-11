INVALID_DATA error for invalid data type in the type field

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data type",
      "details": {
        "api_name": "type",
        "expected_data_type": "text",
        "json_path": "$.client_scripts[*].event_info.type"
      },
      "status": "error"
    }
  ]
}
```
