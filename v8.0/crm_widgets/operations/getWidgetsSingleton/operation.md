# GET /settings/widgets/{widgetIdentifier}
**Operation:** `getWidgetsSingleton` — Get a Specific Widget
> To retrieve the complete configuration details of a specific widget in your Zoho CRM organization, identified by its unique API name or ID.

**Parameters:**
- `widgetIdentifier` (path, string, required) [maxLen=255]: Specify the unique identifier of the widget. This can be either the widget's numeric ID or its API name.

**Responses:**

- **200**: Returns the complete configuration details of the requested widget, including its type, hosting configuration, mobile compatibility, and other metadata. — Schema: `WidgetDetailResponse` [application/json]
    > Represents the successful response for a single widget retrieved by its ID or API name. Contains the full details and configuration of the requested widget.
    schema: `WidgetDetailResponse`
    - `widgets` (array of object `WidgetSummary`) [maxItems=1] **REQ** — Represents the list of widget objects returned in the response. Contains one widget object with the full details and configuration of the requested widget.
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

- **204**: Indicates that the request was successful but no widget data was found for the specified identifier.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

**Scopes:** ZohoCRM.settings.widgets.READ
