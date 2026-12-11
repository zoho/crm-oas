INVALID_DATA error for api_name field when its value exceeds maximum length

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data",
      "details": {
        "api_name": "api_name",
        "maximum_length": 50,
        "json_path": "$.client_scripts[*].client_script_page.selectors.layout.api_name"
      },
      "status": "error"
    }
  ]
}
```
