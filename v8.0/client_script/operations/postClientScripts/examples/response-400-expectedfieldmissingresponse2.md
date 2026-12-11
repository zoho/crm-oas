EXPECTED_FIELD_MISSING error when a required field is missing from a second client script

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
            "json_path": "$.client_scripts[*].client_script_page.selectors.layout.id"
          },
          {
            "api_name": "api_name",
            "json_path": "$.client_scripts[*].client_script_page.selectors.layout.client_scripts.client_script_page.selectors.layout.api_name"
          }
        ]
      },
      "status": "error"
    }
  ]
}
```
