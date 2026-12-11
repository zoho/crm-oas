INVALID_DATA error when the id field contains an incorrect data type

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data type",
      "details": {
        "api_name": "id",
        "expected_data_type": "text",
        "json_path": "$.client_scripts[*].client_script_page.selectors.layout.id"
      },
      "status": "error"
    }
  ]
}
```
