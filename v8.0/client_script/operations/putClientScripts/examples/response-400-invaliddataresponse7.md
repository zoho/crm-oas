INVALID_DATA error for invalid data type on the changelog field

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
