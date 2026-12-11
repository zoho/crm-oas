INVALID_DATA error when the layout field value exceeds the allowed length

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data",
      "details": {
        "api_name": "layout",
        "maximum_length": 1,
        "json_path": "$.client_scripts[*].client_script_page.selectors.layout"
      },
      "status": "error"
    }
  ]
}
```
