INVALID_DATA error for invalid data type in the resource field

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data type",
      "details": {
        "api_name": "resource",
        "expected_data_type": "jsonobject",
        "json_path": "$.client_scripts[*].event_info.resource"
      },
      "status": "error"
    }
  ]
}
```
