Wrapped DEPENDENT_FIELD_MISSING error for a nested wizard field

```json
{
  "wizards": [
    {
      "code": "DEPENDENT_FIELD_MISSING",
      "details": {
        "api_name": "conditional_rules",
        "json_path": "$.wizards[0].screens[0].conditional_rules",
        "dependee": {
          "api_name": "screens",
          "json_path": "$.wizards[0].screens"
        }
      },
      "message": "Dependent field missing",
      "status": "error"
    }
  ]
}
```
