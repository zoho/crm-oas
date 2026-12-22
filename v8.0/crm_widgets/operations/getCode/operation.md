# GET /settings/widgets/{widgetIdentifier}/code
**Operation:** `getCode` — Download Widget Code
> To download the code package for a widget in your Zoho CRM organization, identified by its widget ID or API name.

**Parameters:**
- `version` (query, string, optional) [maxLen=3]: Specify the specific version of the widget source code package to download.
- `widgetIdentifier` (path, string, required) [maxLen=255]: Specify the unique identifier of the widget. This can be either the widget's numeric ID or its API name.

**Responses:**

- **200**: Returns the widget code package as a binary ZIP file for the specified widget. [application/zip]
    > Represents the binary ZIP file containing the widget code package.
    type: string/binary — Represents the binary ZIP file containing the widget code package.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **400**: The widget identifier provided does not match any existing widget, or the widget's code cannot be downloaded because it is externally hosted. Resolution: The widget ID or api_name in the request path must correspond to an existing, internally hosted widget. [application/json]
    > Represents the error response returned when the request is invalid. Contains one of the following error variants: InvalidWidgetIdentifierError, returned when the provided widget ID or api_name does not match any existing widget; or WidgetCodeDownloadNotAllowedError, returned when attempting to download code for an externally hosted widget.
    oneOf:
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
      - `WidgetCodeDownloadNotAllowedError` — Represents the error response returned when attempting to download the code for an externally hosted widget, which is not supported.
        - `code` (string) **REQ** [enum=['NOT_ALLOWED']] — Represents the error code indicating that the requested operation is not permitted.
Possible values:
NOT_ALLOWED - The code download operation is not allowed for externally hosted widgets.
        - `details` (object) **REQ** — Represents additional details about the error, including the index of the resource path that triggered the restriction.
          - `resource_path_index` (integer/int32) **REQ** — Represents the zero-based index of the resource path in the request that caused the download restriction error.
        - `message` (string) **REQ** [enum=['only internal widgets can be downloaded']] — Represents the error message describing why the download request was rejected.
Possible values:
only internal widgets can be downloaded - The widget is externally hosted and its code cannot be downloaded through this API.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response.
Possible values:
error - Indicates that the request was not processed successfully.
      - `WidgetCodeDownloadVersionError` — Represents the error response returned when the version parameter supplied in the widget code download request is invalid.
        - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code indicating why the version parameter for the code download request was rejected.
Possible values:
INVALID_DATA - The version parameter supplied in the request contains invalid data.
        - `details` (object) **REQ** — Represents an object containing additional validation information about the invalid version parameter.
          - `param_name` (string) **REQ** [maxLen=255] — Represents the name of the parameter that failed validation and caused the version error.
        - `message` (string) **REQ** [enum=['invalid version passed']] — Represents the error message describing why the version parameter was rejected.
Possible values:
invalid version passed - The version value supplied in the request is not recognized or supported.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the response, indicating that an error occurred.
Possible values:
error - The request failed due to an invalid version parameter.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

**Scopes:** ZohoCRM.settings.widgets.READ
