### `multipart/form-data` — SamplePostRequest

Sample client script creation request with metadata and code file

```json
{
  "metadata": {
    "client_scripts": [
      {
        "name": "df",
        "description": "sample description",
        "_code": "sample code",
        "client_script_page": {
          "selectors": {
            "module": {
              "id": "111111000000003852",
              "api_name": "Leads"
            },
            "layout": {
              "id": "111111000000003852",
              "api_name": "Leads"
            }
          },
          "definition": "module_clone"
        },
        "event_info": {
          "type": "field",
          "resource": {
            "id": "111111000000005454"
          },
          "name": "onType"
        },
        "changelog": "Creating df"
      }
    ]
  },
  "code": "(binary content of the file to be uploaded, js file)"
}
```
