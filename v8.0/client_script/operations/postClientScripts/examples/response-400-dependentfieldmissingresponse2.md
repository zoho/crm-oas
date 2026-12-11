DEPENDENT_FIELD_MISSING error for a missing dependent field (type)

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
        "api_name": "type",
        "json_path": "$.client_scripts[*].client_script_page.client_scripts.event_info.type"
      },
      "status": "error"
    }
  ]
}
```
