INVALID_DATA error for the changelog field when incorrect data type is provided

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data type",
      "details": {
        "api_name": "changelog",
        "expected_data_type": "text",
        "json_path": "$.client_scripts[*].changelog"
      },
      "status": "error"
    }
  ]
}
```
