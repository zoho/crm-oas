INVALID_DATA error when the description field has an incorrect data type

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data type",
      "details": {
        "api_name": "description",
        "expected_data_type": "text",
        "json_path": "$.client_scripts[*].description"
      },
      "status": "error"
    }
  ]
}
```
