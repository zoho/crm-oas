INVALID_DATA error for an invalid event name on the name field

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "details": {
        "api_name": "name",
        "json_path": "$.client_scripts[0].event_info.name"
      },
      "message": "Event name 'onInvoke' is not valid for name type 'page' on page 'module_list_canvas'",
      "status": "error"
    }
  ]
}
```
