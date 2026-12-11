DEPENDENT_FIELD_MISSING error when the name field has a missing dependent field

```json
{
  "client_scripts": [
    {
      "code": "DEPENDENT_FIELD_MISSING",
      "message": "Dependent field is missing",
      "details": {
        "dependee": {
          "api_name": "definition",
          "json_path": "$.client_scripts[*].client_script_page.definition"
        },
        "api_name": "name",
        "json_path": "$.client_scripts[*].client_script_page.client_scripts.event_info.name"
      },
      "status": "error"
    }
  ]
}
```
