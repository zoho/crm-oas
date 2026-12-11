COMPILATION_ERROR on client script update when the field _code failed compilation

```json
{
  "client_scripts": [
    {
      "code": "COMPILATION_ERROR",
      "details": {
        "api_name": "_code",
        "json_path": "$.client_scripts[0]._code",
        "errors": [
          {
            "line": 1,
            "index": 0,
            "message": "error message"
          }
        ]
      },
      "message": "client script compilation failed",
      "status": "error"
    }
  ]
}
```
