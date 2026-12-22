Bulk widget deletion with mixed success and failure results

```json
{
  "widgets": [
    {
      "code": "SUCCESS",
      "details": {
        "id": "111111000000129101"
      },
      "message": "widget deleted successfully",
      "status": "success"
    },
    {
      "code": "INVALID_DATA",
      "details": {
        "id": "111111000000129082"
      },
      "message": "the given id seems to be invalid",
      "status": "error"
    }
  ]
}
```
