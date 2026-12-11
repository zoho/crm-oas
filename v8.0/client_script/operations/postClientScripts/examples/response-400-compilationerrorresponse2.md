COMPILATION_ERROR when client script code fails to compile (top-level response)

```json
{
  "code": "COMPILATION_ERROR",
  "details": {
    "param_name": "code",
    "errors": [
      {
        "line": 3,
        "index": 0,
        "message": "error message"
      }
    ]
  },
  "message": "client script compilation failed",
  "status": "error"
}
```
