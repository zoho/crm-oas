LIMIT_EXCEEDED error when the per-page client scripts limit of 30 is reached

```json
{
  "client_scripts": [
    {
      "code": "LIMIT_EXCEEDED",
      "details": {
        "api_name": "client_scripts",
        "limit": 30,
        "json_path": "$.client_scripts[0]"
      },
      "message": "sorry, you have reached the client scripts limit of 30 for this page",
      "status": "error"
    }
  ]
}
```
