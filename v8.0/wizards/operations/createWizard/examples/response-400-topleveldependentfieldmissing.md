400 error occurs when top-level dependent field missing from wizard creation request

```json
{
  "status": "error",
  "code": "DEPENDENT_FIELD_MISSING",
  "message": "Dependent field missing",
  "details": {
    "api_name": "screens",
    "json_path": "$.wizards[0].screens",
    "dependee": {
      "api_name": "module",
      "json_path": "$.wizards[0].module"
    }
  }
}
```
