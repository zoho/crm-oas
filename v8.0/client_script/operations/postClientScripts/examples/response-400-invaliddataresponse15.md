INVALID_DATA error when the description field contains invalid data

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data",
      "details": {
        "api_name": "description",
        "maximum_length": 250,
        "json_path": "$.client_scripts[*].description"
      },
      "status": "error"
    }
  ]
}
```
