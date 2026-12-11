INVALID_DATA error when id field value exceeds maximum length.

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data",
      "details": {
        "api_name": "id",
        "maximum_length": 20,
        "json_path": "$.client_scripts[*].client_script_page.selectors.module.id"
      },
      "status": "error"
    }
  ]
}
```
