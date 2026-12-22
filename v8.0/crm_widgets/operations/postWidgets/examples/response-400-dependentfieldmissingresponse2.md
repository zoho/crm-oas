DEPENDENT_FIELD_MISSING error when the index field is absent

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
        "api_name": "index",
        "json_path": "$.widgets[0].hosting.index"
      },
      "message": "dependent field index is missing",
      "status": "error"
    }
  ]
}
```
