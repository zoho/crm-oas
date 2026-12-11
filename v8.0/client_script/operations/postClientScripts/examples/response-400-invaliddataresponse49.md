INVALID_DATA error for unsupported value in the definition field

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data",
      "details": {
        "api_name": "definition",
        "supported_values": [
          "module_create",
          "module_edit",
          "module_clone",
          "module_list",
          "module_detail",
          "module_view_canvas",
          "module_quick_create",
          "module_view_mobilecanvas",
          "module_list_canvas",
          "module_create_canvas",
          "module_wizard_create",
          "module_wizard_edit",
          "commands",
          "module_edit_canvas",
          "module_clone_canvas"
        ],
        "json_path": "$.client_scripts[*].client_script_page.definition"
      },
      "status": "error"
    }
  ]
}
```
