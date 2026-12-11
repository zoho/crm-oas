COMPILATION_ERROR when client script code fails to compile (field: _code)

```json
{
  "client_scripts": [
    {
      "code": "COMPILATION_ERROR",
      "details": {
        "json_path": "$.client_scripts[0]._code",
        "api_name": "_code",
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
