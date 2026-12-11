INVALID_DATA error when invalid data type for the id field is provided.

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data type",
      "details": {
        "api_name": "id",
        "expected_data_type": "text",
        "json_path": "$.client_scripts[*].client_script_page.selectors.module.id"
      },
      "status": "error"
    }
  ]
}
```
