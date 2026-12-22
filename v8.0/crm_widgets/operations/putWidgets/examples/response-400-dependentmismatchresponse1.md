DEPENDENT_MISMATCH error when the type field value does not match the dependent field

```json
{
  "widgets": [
    {
      "code": "DEPENDENT_MISMATCH",
      "details": {
        "dependee": {
          "api_name": "mobile_compatible",
          "json_path": "$.widgets[0].mobile_compatible"
        },
        "api_name": "type",
        "json_path": "$.widgets[0].type"
      },
      "message": "dependent field is not matching",
      "status": "error"
    }
  ]
}
```
