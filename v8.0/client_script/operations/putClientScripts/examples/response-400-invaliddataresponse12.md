INVALID_DATA error for unsupported value in the state field

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data",
      "details": {
        "api_name": "state",
        "supported_values": [
          "active",
          "inactive"
        ],
        "json_path": "$.client_scripts[*].state"
      },
      "status": "error"
    }
  ]
}
```
