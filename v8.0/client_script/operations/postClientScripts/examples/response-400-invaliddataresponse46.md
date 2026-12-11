INVALID_DATA error for invalid data in the id field (regex violation)

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data",
      "details": {
        "api_name": "id",
        "regex": "^[1-9][0-9]*$",
        "json_path": "$.client_scripts[*].client_script_page.selectors.wizard.id"
      },
      "status": "error"
    }
  ]
}
```
