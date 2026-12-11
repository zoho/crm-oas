INVALID_DATA error for incorrect data type in the event_info field

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data type",
      "details": {
        "api_name": "event_info",
        "expected_data_type": "jsonobject",
        "json_path": "$.client_scripts[*].event_info"
      },
      "status": "error"
    }
  ]
}
```
