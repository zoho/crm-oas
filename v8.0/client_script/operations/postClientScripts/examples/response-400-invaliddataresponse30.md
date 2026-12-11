INVALID_DATA error when the layout field contains an incorrect data type

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data type",
      "details": {
        "api_name": "layout",
        "expected_data_type": "jsonobject",
        "json_path": "$.client_scripts[*].client_script_page.selectors.layout"
      },
      "status": "error"
    }
  ]
}
```
