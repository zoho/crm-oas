DEPENDENT_MISMATCH error when event_info.name does not match event_info.type

```json
{
  "client_scripts": [
    {
      "code": "DEPENDENT_MISMATCH",
      "details": {
        "dependee": {
          "api_name": "type",
          "json_path": "$.client_scripts[0].event_info.type"
        },
        "api_name": "name",
        "json_path": "$.client_scripts[0].event_info.name",
        "supported_values": [
          "onLoad",
          "onSave",
          "onChange",
          "onCustomViewLoad",
          "onBeforeCustomViewChange",
          "onTransition",
          "onTransitionBegin",
          "onBeforeTransition",
          "onBeforeSave"
        ]
      },
      "message": "Dependent Field is not matching",
      "status": "error"
    }
  ]
}
```
