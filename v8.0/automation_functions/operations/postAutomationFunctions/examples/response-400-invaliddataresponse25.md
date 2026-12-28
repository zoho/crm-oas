Error for Argument Name Field Exceeds Maximum Length

```json
{
  "functions": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data",
      "details": {
        "api_name": "name",
        "maximum_length": 100,
        "json_path": "$.functions[*].arguments[*].name"
      },
      "status": "error"
    }
  ]
}
```
