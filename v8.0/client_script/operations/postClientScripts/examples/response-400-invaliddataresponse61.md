INVALID_DATA error for the name field when its value exceeds maximum length

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data",
      "details": {
        "api_name": "name",
        "maximum_length": 30,
        "json_path": "$.client_scripts[*].event_info.name"
      },
      "status": "error"
    }
  ]
}
```
