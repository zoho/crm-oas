Action reuse not allowed across conditional rules

```json
{
  "wizards": [
    {
      "code": "NOT_ALLOWED",
      "details": {
        "api_name": "id",
        "json_path": "$.wizards[0].containers[0].screens[0].conditional_rules[0].actions[0].id"
      },
      "message": "Already existing actions can not be reused for new conditional rules. Please associate a new action.",
      "status": "error"
    }
  ]
}
```
