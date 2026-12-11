EXPECTED_FIELD_MISSING error when a required field is absent from the request

```json
{
  "client_scripts": [
    {
      "code": "EXPECTED_FIELD_MISSING",
      "message": "One of the required fields is missing",
      "details": {
        "expected_fields": [
          {
            "api_name": "id",
            "json_path": "$.client_scripts[*].client_script_page.selectors.module.id"
          },
          {
            "api_name": "api_name",
            "json_path": "$.client_scripts[*].client_script_page.selectors.module.client_scripts.client_script_page.selectors.module.api_name"
          }
        ]
      },
      "status": "error"
    }
  ]
}
```
