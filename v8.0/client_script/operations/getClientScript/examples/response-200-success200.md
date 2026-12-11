Successful retrieval of a client script by ID

```json
{
  "client_scripts": [
    {
      "id": "5725767000001234001",
      "rid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "name": "Lead onSave",
      "description": "Runs pre-save checks",
      "size": 12034,
      "state": "active",
      "source": "crm",
      "event_info": {
        "type": "page",
        "name": "onLoad",
        "arguments": null
      },
      "created_by": {
        "id": "12345",
        "name": "..."
      },
      "created_time": "2026-01-10T09:00:00+05:30",
      "modified_by": {
        "id": "12345",
        "name": "..."
      },
      "modified_time": "2026-02-19T10:20:00+05:30",
      "client_script_page": {
        "id": "123456789",
        "definition": "module_create"
      },
      "hosting": {
        "url": "https://..."
      },
      "precedence": 1
    }
  ]
}
```
