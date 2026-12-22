# GET /settings/widgets
**Operation:** `getWidgets` — Get Widgets
> To retrieve the list of widgets configured in your Zoho CRM organization, including metadata and configuration details for each widget.

**Parameters:**
- `source` (query, string, optional) [maxLen=10]: Specify the widget source to filter the response.
- `type` (query, string, optional) [maxLen=30]: Specify the widget type to filter the response.
- `state` (query, string, optional) [enum=['active', 'inactive']]: Specify the widget state to filter the response.

**Responses:**

- **200**: Returns a list of widgets matching the query criteria, including full configuration details for each widget. — Schema: `WidgetListResponse` [application/json]
    > Represents the successful response to a list widgets request. Contains an array of widget objects with full configuration details, including identifiers, name, type, source, hosting configuration, creation and modification metadata, state, and compatibility flags.
    schema: `WidgetListResponse`
    - `widgets` (array of object `WidgetSummary`) [maxItems=200] **REQ** — Represents the list of widget objects returned for the query. Each item in the array contains the full configuration details of a widget, including identifiers, name, type, source, hosting configuration, creation and modification metadata, state, and compatibility flags.
      schema: `WidgetSummary`
      - `created_time` (string/date-time) **REQ** — Represents the date and time at which the widget was created.
      - `hosting` (object `WidgetHostingDetails`) **REQ** — Represents the hosting configuration of a widget, including the hosting type (zoho or external), the entry point (start page), an optional base URL, and the uploaded package file name.
        schema: `WidgetHostingDetails`
        - `file_name` (string) **REQ** [maxLen=100, nullable] — Represents the name of the uploaded package file for the widget. This field is applicable when the widget is hosted on Zoho's infrastructure and the code is deployed as a packaged zip file.
        - `index` (string) [maxLen=250] — Represents the start page (entry point) of the widget, typically the path to the index file within the hosted package.
        - `type` (string) **REQ** [enum=['zoho', 'external']] — Represents the hosting type of the widget.
Possible values:
zoho - The widget is hosted on Zoho's infrastructure and deployed as an uploaded package file.
external - The widget is hosted on an external server and accessed via a secure URL.
        - `url` (string) **REQ** [maxLen=1000] — Represents the base URL of the widget. For externally hosted widgets, this is the secure HTTPS URL from which the widget is served.
      - `description` (string) **REQ** [maxLen=250] — Represents the text description of the widget, providing additional context about its purpose.
      - `source` (string) **REQ** [enum=['crm', 'extension']] — Represents the origin of the widget, indicating whether it was created natively within CRM or via an extension.
Possible values:
crm - The widget was created natively within Zoho CRM.
extension - The widget was created through a CRM extension.
      - `type` (string) **REQ** [maxLen=50] — Represents the type of the widget.
      - `created_by` (object `CreatorReference`) **REQ** — Represents a lightweight user reference for the user who created the widget, including the unique identifier and display name.
        schema: `CreatorReference`
        - `name` (string) **REQ** [maxLen=255] — Represents the display name of the user who created the widget.
        - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the user who created the widget.
      - `modified_time` (string/date-time) **REQ** [nullable] — Represents the date and time at which the widget was last modified. Returns null if the widget has not been modified since creation.
      - `api_name` (string) **REQ** [maxLen=50] — Represents the unique API name of the widget, used to identify and reference the widget programmatically.
      - `associated` (boolean) **REQ** — Indicates whether the widget is associated with another CRM component, such as an extension.
Possible values:
true - The widget is associated with one or more CRM components.
false - The widget is not associated with any CRM component.
      - `name` (string) **REQ** [maxLen=30] — Represents the display name of the widget.
      - `modified_by` (object `NullableModifierReference`) **REQ** — Represents a nullable reference to the user who last modified the widget. Contains the user's ID and name when the widget has been modified, or null when the widget has never been modified.
        oneOf:
            - `name` (string) **REQ** [maxLen=255] — Represents the name of the user who last modified the widget.
            - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the user who last modified the widget.
            type: null — Represents the absence of a modifier reference, indicating that the widget has never been modified.
      - `mobile_compatible` (boolean) **REQ** — Indicates whether the widget is compatible with the Zoho CRM mobile application.
Possible values:
true - The widget supports mobile devices.
false - The widget does not support mobile devices.
      - `state` (string) **REQ** [maxLen=255] — Represents the current state of the widget, indicating whether it is active or inactive.
      - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the widget.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **204**: Indicates that the request was successful but no widgets matched the query criteria.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **400**: The value given for the parameter is invalid. Resolution: The type query parameter must be set to a supported widget type value. — Schema: `InvalidWidgetTypeQueryError` [application/json]
    > Represents the error response returned when the type query parameter is empty or does not match one of the supported widget types. Contains an error code, message, status, and validation details identifying the invalid parameter.
    schema: `InvalidWidgetTypeQueryError`
    - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code identifying the type of validation failure.
Possible values:
INVALID_DATA - The value provided for the type query parameter is not a supported widget type or is empty.
    - `details` (object) **REQ** — Represents an object containing validation details about the invalid query parameter that caused the error.
      - `param_name` (string) **REQ** [maxLen=255] — Represents the name of the query parameter for which the invalid value was submitted.
    - `message` (string) **REQ** [enum=['the value given for the parameter is invalid']] — Represents the error message describing the validation failure.
Possible values:
the value given for the parameter is invalid - The value provided for the type query parameter is not one of the supported widget types or is empty.
    - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response for this error condition.
Possible values:
error - Indicates that the request failed due to an invalid type query parameter value.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

**Scopes:** ZohoCRM.settings.widgets.READ
