DEPENDENT_FIELD_MISSING error when the url field is absent for the selected hosting type

```json
{
  "widgets": [
    {
      "code": "DEPENDENT_FIELD_MISSING",
      "details": {
        "dependee": {
          "api_name": "type",
          "json_path": "$.widgets[0].hosting.type"
        },
        "api_name": "url",
        "json_path": "$.widgets[0].hosting.url"
      },
      "message": "Dependent Field missing",
      "status": "error"
    }
  ]
}
```
