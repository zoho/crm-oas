MANDATORY_NOT_FOUND error when a nested id field is missing

```json
{
  "client_scripts": [
    {
      "code": "MANDATORY_NOT_FOUND",
      "message": "required field not found",
      "details": {
        "api_name": "id",
        "json_path": "$.client_scripts[*].client_script_page.selectors.wizard.id"
      },
      "status": "error"
    }
  ]
}
```
