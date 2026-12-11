INVALID_DATA error for the changelog field when its value exceeds maximum length

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data",
      "details": {
        "api_name": "changelog",
        "maximum_length": 250,
        "json_path": "$.client_scripts[*].changelog"
      },
      "status": "error"
    }
  ]
}
```
