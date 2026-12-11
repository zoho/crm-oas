INVALID_DATA error when the invalid data type is provided for the id field

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data type",
      "details": {
        "api_name": "id",
        "expected_data_type": "text",
        "json_path": "$.client_scripts[*].event_info.resource.id"
      },
      "status": "error"
    }
  ]
}
```
