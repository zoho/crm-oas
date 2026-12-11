INVALID_DATA error when resource (child) is missing for a field-type event

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "details": {
        "api_name": "resource",
        "json_path": "$.client_scripts[0].event_info.resource"
      },
      "message": "Resource (child) is required for event type 'field'",
      "status": "error"
    }
  ]
}
```
