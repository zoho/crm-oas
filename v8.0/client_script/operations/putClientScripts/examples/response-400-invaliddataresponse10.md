INVALID_DATA error when the state field contains an incorrect data type

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data type",
      "details": {
        "api_name": "state",
        "expected_data_type": "text",
        "json_path": "$.client_scripts[*].state"
      },
      "status": "error"
    }
  ]
}
```
