# DELETE /settings/widgets/{widgetIdentifier}
**Operation:** `deleteWidgetsByIdentifier` — Delete a Widget by Identifier
> To delete a specific widget identified by its unique API name or ID in your Zoho CRM organization.

**Parameters:**
- `widgetIdentifier` (path, string, required) [maxLen=255]: Specify the unique identifier of the widget. This can be either the widget's numeric ID or its API name.

**Responses:**

- **200**: Returns the deletion result for the specified widget. — Schema: `WidgetBulkDeleteResponse` [application/json]
    > Represents the response returned after a bulk widget delete operation in Zoho CRM, containing per-item operation results that indicate the success or failure of each individual delete request.
    schema: `WidgetBulkDeleteResponse`
    - `widgets` (array of object `WidgetOperationResult`) [maxItems=200] — Represents the list of per-item operation results for the bulk delete request. Each item in the array indicates the outcome of the delete operation for a corresponding widget, including a status code, message, and details referencing the affected widget.
      schema: `WidgetOperationResult`
      - `code` (string) [maxLen=255] — Represents the status code indicating the outcome of the widget operation.
      - `details` (object `WidgetReferenceDetails`) — Represents a widget reference identifying a widget created or affected by an operation, using its ID and API name.
        schema: `WidgetReferenceDetails`
        - `api_name` (string) [maxLen=255] — Represents the API name of the widget created or affected by the operation.
        - `id` (string) [maxLen=255] — Represents the unique identifier of the widget created or affected by the operation.
      - `message` (string) [maxLen=255] — Represents the message describing the result of the widget operation.
      - `status` (string) [maxLen=255] — Represents the status of the widget operation, indicating whether it succeeded or failed.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **400**: The widget cannot be deleted or the identifier is invalid. Resolution: The widget must not be associated with any components before deletion, and the widget ID or API name in the request must match an existing widget. [application/json]
    > Represents a 400 Bad Request error response. Contains one of the following error variants:

WidgetDeletionNotAllowedError - Returned when the widget is associated with one or more components and cannot be deleted.

InvalidWidgetIdentifierError - Returned when the provided widget ID or API name does not match any existing widget.
    oneOf:
      - `WidgetDeletionNotAllowedError` — Represents an error response returned when a widget cannot be deleted because it is associated with one or more other CRM components.
        - `code` (string) **REQ** [enum=['NOT_ALLOWED']] — Represents the error code indicating the deletion is not allowed.
Possible values:
NOT_ALLOWED - The widget cannot be deleted because it is associated with one or more other components.
        - `details` (object) **REQ** — Represents the error details returned when the deletion request is blocked, including context about the associated component.
          - `resource_path_index` (integer/int32) **REQ** — Represents the index of the resource path in the request that corresponds to the widget blocked from deletion.
        - `message` (string) **REQ** [enum=['the widget is been associated with one or more component(s)']] — Represents the error message describing why the deletion was not allowed.
Possible values:
the widget is been associated with one or more component(s) - The widget is currently linked to one or more CRM components and cannot be deleted.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the delete operation response.
Possible values:
error - Indicates the delete request failed because the widget is associated with one or more other components.
      - `InvalidWidgetIdentifierError` — Represents the error response returned when the provided widget ID or api_name does not match any existing widget in the Zoho CRM organization.
        - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code indicating the type of failure.
Possible values:
INVALID_DATA - The provided widget ID or api_name does not match any existing widget.
        - `details` (object) **REQ** — Represents an object containing additional details about the validation failure.
          - `resource_path_index` (integer/int32) **REQ** — Represents the index position in the request path that references the invalid widget identifier.
        - `message` (string) **REQ** [enum=['the id or api_name given seems to be invalid']] — Represents the error message describing the nature of the failure.
Possible values:
the id or api_name given seems to be invalid - The provided widget ID or api_name does not match any existing widget.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response for this error.
Possible values:
error - Indicates that the request failed due to an invalid widget identifier.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **403**: Permission denied to perform this action on the widget. Resolution: The CRM administrator must grant the required widget settings permission to the user's profile. — Schema: `NoPermissionError` [application/json]
    > Represents the error response returned when the user's profile does not have the required permission to perform the requested action on widget settings.
    schema: `NoPermissionError`
    - `code` (string) **REQ** [enum=['NO_PERMISSION']] — Represents the error code indicating a permission denial.
Possible values:
NO_PERMISSION - The user's profile does not have the required permission to perform the action on widget settings.
    - `details` (object) **REQ** — Represents an object containing details about the missing permissions that caused the error.
      - `permissions` (array of string) [maxItems=5] **REQ** — Represents the list of permission names that the user's profile is missing for the requested action.
        items: [maxLen=255]
    - `message` (string) **REQ** [enum=['no permission to perform an action on this record']] — Represents the error message describing the permission denial.
Possible values:
no permission to perform an action on this record - The user does not have the required profile permission to perform the action on the requested widget resource.
    - `status` (string) **REQ** [enum=['error']] — Represents the status of the response.
Possible values:
error - Indicates that the request failed due to a permission denial.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

**Scopes:** ZohoCRM.settings.widgets.DELETE
