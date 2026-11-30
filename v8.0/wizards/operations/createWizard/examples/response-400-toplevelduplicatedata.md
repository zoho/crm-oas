400 error when duplicate wizard name is at the top level of the request

```json
{
  "status": "error",
  "code": "DUPLICATE_DATA",
  "message": "Duplicate wizard name",
  "details": {
    "api_name": "name",
    "json_path": "$.wizards[0].name"
  }
}
```
