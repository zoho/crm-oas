INVALID_DATA error for unsupported value in the type field

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data",
      "details": {
        "api_name": "type",
        "supported_values": [
          "page",
          "field",
          "multiselectfield",
          "subform",
          "blueprint",
          "button",
          "icon",
          "text",
          "mandatory_form_events",
          "tag",
          "global",
          "notes"
        ],
        "json_path": "$.client_scripts[*].event_info.type"
      },
      "status": "error"
    }
  ]
}
```
