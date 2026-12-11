INVALID_DATA error for the name field when the unsupported value provided

```json
{
  "client_scripts": [
    {
      "code": "INVALID_DATA",
      "message": "Invalid data",
      "details": {
        "api_name": "name",
        "supported_values": [
          "onLoad",
          "onSave",
          "onChange",
          "onCustomViewLoad",
          "onBeforeCustomViewChange",
          "onTransition",
          "onTransitionBegin",
          "onBeforeTransition",
          "onBeforeSave",
          "onType",
          "onBeforeUpdate",
          "onCellChange",
          "onRowAdd",
          "onRowClone",
          "beforeRowDelete",
          "onRowDelete",
          "beforeRowUpdate",
          "beforeTransition",
          "afterTransition",
          "onBeforeAdd",
          "onBeforeMandatoryFormSave",
          "onMandatoryFormLoad",
          "onTagChanged",
          "onClick",
          "onInvoke"
        ],
        "json_path": "$.client_scripts[*].event_info.name"
      },
      "status": "error"
    }
  ]
}
```
