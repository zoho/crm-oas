INVALID_DATA error where the invalid data type is provided for the api_name field

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data type",
      "details": {
        "api_name": "api_name",
        "expected_data_type": "text",
        "json_path": "$.client_scripts[*].client_script_page.selectors.module.api_name"
      },
      "status": "error"
    }
  ]
}
```
