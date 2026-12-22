INVALID_DATA error when the provided type field value is invalid

```json
{
  "widgets": [
    {
      "code": "INVALID_DATA",
      "details": {
        "api_name": "type",
        "json_path": "$.widgets[0].type",
        "supported_values": [
          "related_list",
          "webtab",
          "sales_signals",
          "home_page_dashboard",
          "custom_button",
          "setup_page",
          "wizard",
          "blueprint",
          "record_list",
          "record_detail"
        ]
      },
      "message": "the given value is invalid",
      "status": "error"
    }
  ]
}
```
