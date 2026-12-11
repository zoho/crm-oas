INVALID_DATA error for id field when its value fails regex validation

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data",
      "details": {
        "api_name": "id",
        "regex": "^[1-9][0-9]*$",
        "json_path": "$.client_scripts[*].client_script_page.selectors.layout.id"
      },
      "status": "error"
    }
  ]
}
```
