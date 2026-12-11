AMBIGUITY_DURING_PROCESSING error when request contains ambiguous layout identifier

```json
{
  "client_scripts": [
    {
      "code": "AMBIGUITY_DURING_PROCESSING",
      "details": {
        "ambiguity_due_to": [
          {
            "api_name": "id",
            "json_path": "$.client_scripts[0].client_script_page.selectors.layout.id"
          },
          {
            "api_name": "api_name",
            "json_path": "$.client_scripts[0].client_script_page.selectors.layout.api_name"
          }
        ]
      },
      "message": "ambiguity while processing the request",
      "status": "error"
    }
  ]
}
```
