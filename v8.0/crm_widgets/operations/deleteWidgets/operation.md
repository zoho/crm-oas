# DELETE /settings/widgets
**Operation:** `deleteWidgets` — Delete Widgets
> To delete one or more widgets from your Zoho CRM organization in a single request.

**Parameters:**
- `ids` (query, string/int64, required) [maxLen=19, minLen=1, pattern=^[0-9]+$]: Specify the IDs of the widgets to delete. Accepts comma-separated values.

**Schemas:**
`InvalidWidgetIdMultiStatusError`:
  > Represents a multi-status error item indicating an invalid widget identifier in a bulk delete request.
  - `code` (string) **REQ** [const=INVALID_DATA] — Represents the error code for an invalid widget identifier.
Possible values:
INVALID_DATA - The widget ID provided in the bulk delete request is invalid.
  - `details` (object) **REQ** — Represents the details of the validation error, including the identifier that failed validation.
    - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the widget ID that was determined to be invalid during the bulk delete operation.
  - `message` (string) **REQ** [const=the given id seems to be invalid] — Represents the error message describing the invalid widget identifier issue.
Possible values:
the given id seems to be invalid - The widget ID supplied in the request does not correspond to an existing widget.
  - `status` (string) **REQ** [const=error] — Represents the status of the individual item in the multi-status response.
Possible values:
error - The operation for this item failed due to an invalid widget identifier.
`WidgetMultiStatusResult`:
  > Represents a 207 Multi-Status item for bulk delete operations, including result code, message, and reference details.
  - `code` (string) [const=SUCCESS] — Represents the result code for the bulk delete operation item.
Possible values:
SUCCESS - The widget was successfully deleted.
  - `details` (object `WidgetReferenceDetails`) — Represents a widget reference identifying a widget created or affected by an operation, using its ID and API name.
  - `message` (string) [maxLen=255] — Represents the message describing the outcome of the bulk delete operation for the widget item.
  - `status` (string) [const=success] — Represents the status of the bulk delete operation for the widget item.
Possible values:
success - The delete operation for this widget completed successfully.
`WidgetReferenceDetails`:
  > Represents a widget reference identifying a widget created or affected by an operation, using its ID and API name.
  - `api_name` (string) [maxLen=255] — Represents the API name of the widget created or affected by the operation.
  - `id` (string) [maxLen=255] — Represents the unique identifier of the widget created or affected by the operation.

**Responses:**

- **200**: Returns the deletion results for all widgets in the request, where every item in the response was processed successfully. — Schema: `WidgetBulkDeleteResponse` [application/json]
    > Represents the response returned after a bulk widget delete operation in Zoho CRM, containing per-item operation results that indicate the success or failure of each individual delete request.
    schema: `WidgetBulkDeleteResponse`
    - `widgets` (array of object `WidgetOperationResult`) [maxItems=200] — Represents the list of per-item operation results for the bulk delete request. Each item in the array indicates the outcome of the delete operation for a corresponding widget, including a status code, message, and details referencing the affected widget.
      schema: `WidgetOperationResult`
      - `code` (string) [maxLen=255] — Represents the status code indicating the outcome of the widget operation.
      - `details` (object `WidgetReferenceDetails`) — Represents a widget reference identifying a widget created or affected by an operation, using its ID and API name.
      - `message` (string) [maxLen=255] — Represents the message describing the result of the widget operation.
      - `status` (string) [maxLen=255] — Represents the status of the widget operation, indicating whether it succeeded or failed.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **207**: Returns a multi-status response. Each item in the widgets array independently indicates success or failure for the corresponding widget in the bulk delete request, where at least one item succeeded and at least one item failed due to an invalid widget identifier. [application/json]
    > Represents the multi-status response wrapper for a bulk widget delete operation, containing an array of per-item results where each item independently indicates success or failure.
    - `widgets` (array of object) [minItems=2, maxItems=200] **REQ** — Represents the array of per-item deletion results for the multi-status response, where each item is either a successful deletion result or an error indicating an invalid widget identifier.
      oneOf:
        - `WidgetMultiStatusResult` — Represents a 207 Multi-Status item for bulk delete operations, including result code, message, and reference details.
        - `InvalidWidgetIdMultiStatusError` — Represents a multi-status error item indicating an invalid widget identifier in a bulk delete request.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **400**: One or more widget identifiers in the bulk delete request are invalid or a required parameter is missing. Resolution: The request must include valid widget identifiers, and all required parameters must be provided. [application/json]
    > Represents the error response body returned when a bulk widget delete request fails due to invalid or missing input, containing a widgets array of error objects.
    oneOf:
        - `widgets` (array of object `InvalidWidgetIdMultiStatusError`) [maxItems=25] **REQ** — Represents the array of error objects returned when one or more widget identifiers in the delete request are invalid.
      - `RequiredParameterMissingError` — Represents the error response returned when a required parameter is not provided in the request. Includes the error code, status, message, and details about the missing parameter.
        - `code` (string) **REQ** [enum=['REQUIRED_PARAM_MISSING']] — Represents the error code indicating that a required parameter is missing.
Possible values:
REQUIRED_PARAM_MISSING - The request is missing a required parameter.
        - `details` (object) **REQ** — Represents an object containing additional details about the missing parameter, including the name of the parameter that was not provided.
          - `param_name` (string) **REQ** [maxLen=255] — Represents the name of the required parameter that was not provided in the request.
        - `message` (string) **REQ** [enum=[2 values]] — Represents the error message describing the missing parameter condition.
Possible values:
One of the expected param is missing - Indicates that a required parameter was not included in the request.
One of the expected parameter is missing - Indicates that a required parameter was not included in the request.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the response, indicating that the request resulted in an error.
Possible values:
error - The request failed due to a missing required parameter.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **403**: Permission denied to perform the delete operation on widgets. Resolution: The CRM administrator must grant the required widget settings permission to the user's profile. — Schema: `NoPermissionError` [application/json]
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
