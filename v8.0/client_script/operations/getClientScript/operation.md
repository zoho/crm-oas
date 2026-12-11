# GET /settings/client_scripts/{clientScriptId}
**Operation:** `getClientScript` — Get a Client Script by ID
> To retrieve the details of a client script configured for a specific ID in your Zoho CRM organization. A page represents a particular UI context in Zoho CRM, such as a module detail page, create page, edit page, or canvas page, where client scripts are executed.

**Parameters:**
- `clientScriptId` (path, string, required) [maxLen=255]: Specify the unique ID of the client script.

**Responses:**

- **200**: Returns the list of client scripts configured for the specified client script ID, along with their details such as script identifier, name, associated module, event information, status, and other configuration metadata. — Schema: `GetclientscriptsResponse200` [application/json]
    > Represents the success response returned when client scripts associated with the specified page are found. Contains a list of client scripts configured for that page, including details such as the script identifier, name, associated module, event information, status, and other configuration metadata.
    schema: `GetclientscriptsResponse200`
    - `client_scripts` (array of object `GETClientScriptsNested`) [minItems=1, maxItems=30] **REQ** — Represents the list of client scripts configured for the specified page. Each object in the array contains details such as the script identifier, name, associated module, event information, status, and other configuration metadata.
      schema: `GETClientScriptsNested`
      - `created_time` (string/date-time) **REQ** — Represents the date and time when the client script was created.
      - `hosting` (object `GETHostingNested`) **REQ** — Represents the hosting configuration for a client script, including the URL of the hosted resource.
        schema: `GETHostingNested`
        - `url` (string) **REQ** [maxLen=500] — Represents the URL of the hosted client script resource.
      - `description` (string) **REQ** [maxLen=250] — Represents the description of the client script.
      - `source` (string) **REQ** [maxLen=30] — Represents the source from which the client script was created.
      - `client_script_page` (object `GETClientScriptPageNested`) **REQ** — Represents a client script page object, including its unique identifier and page definition type.
        schema: `GETClientScriptPageNested`
        - `definition` (string) **REQ** [maxLen=30] — Represents the API name of the page definition type to which the client script is attached.
        - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the client script page.
      - `rid` (string/uuid) **REQ** [maxLen=50, minLen=36, pattern=^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$] — Represents the resource identifier (RID) associated with the client script.
      - `created_by` (object `GETCreatedByNested`) **REQ** — Represents the user who created the client script, including their unique identifier and name.
        schema: `GETCreatedByNested`
        - `name` (string) **REQ** [maxLen=255] — Represents the name of the user who created the client script.
        - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the user who created the client script.
      - `precedence` (integer/int32) **REQ** — Represents the execution order of the client script relative to other scripts on the same page.
      - `modified_time` (string/date-time) **REQ** [nullable] — Represents the date and time when the client script was last modified.
      - `size` (integer/int32) **REQ** — Represents the file size of the client script in bytes.
      - `event_info` (object `GETEventInfoNested`) **REQ** — Represents the event configuration associated with a client script, including the event name, type, arguments, and the resource that triggers the event.
        schema: `GETEventInfoNested`
      - `name` (string) **REQ** [maxLen=30] — Represents the name of the client script.
      - `modified_by` (object) **REQ** — Represents the user who last modified the client script.
        oneOf:
          - `GETModifiedByNested` — Represents the user who last modified the client script, including their unique identifier and name.
            - `name` (string) **REQ** [maxLen=255] — Represents the name of the user who last modified the client script.
            - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the user who last modified the client script.
            type: null — Represents the absence of a modifier, returned when the client script has not been modified since it was created.
      - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the client script.
      - `state` (string) **REQ** [maxLen=8, enum=['active', 'inactive']] — Represents the current activation state of the client script.
Possible values:
active - The client script is enabled and executes on the associated CRM page.
inactive - The client script is disabled and does not execute.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **204**: Indicates that no client scripts are configured for the specified client script ID.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **400**: The API is not supported for client portal users or the selected domain. Resolution: The request must originate from a supported domain and must not be made by a client portal user. [application/json]
    > Represents the error response returned when the request cannot be processed. Contains one of the following error structures:
ClientPortalUserNotSupportedErrorResponse - API not supported for client portal users.
DomainNotSupportedErrorResponse - API not supported for selected domains.
    oneOf:
      - `ClientPortalUserNotSupportedErrorResponse` — Represents the error response returned when the requested Client Script API operation is not supported for client portal users.
        - `client_scripts` (array of object) [minItems=1, maxItems=1] **REQ** — Represents the list of error entries indicating that the API is not supported for client portal users.
          - `code` (string) **REQ** [enum=['API_NOT_SUPPORTED']] — Represents the error code indicating that the API is not supported for client portal users.
Possible values:
API_NOT_SUPPORTED - The requested API operation is not supported for client portal users.
          - `details` (object) **REQ** — Represents the additional details about the error, including the unsupported login user type that triggered the restriction.
            - `unsupported_login_user_type` (string) **REQ** [maxLen=255] — Represents the login user type that is not supported for this API operation.
          - `message` (string) **REQ** [enum=['api not supported for client portal user']] — Represents the error message describing why the request failed.
Possible values:
api not supported for client portal user - The requested API operation is not available for client portal users.
          - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response for this error entry.
Possible values:
error - Indicates that the request failed because the API is not supported for client portal users.
      - `DomainNotSupportedErrorResponse` — Represents the error response returned when the Client Script API is not supported for the selected domain, including the error code, status, message, and list of supported domains.
        - `client_scripts` (array of object) [minItems=1, maxItems=1] **REQ** — Represents the list of client script error entries returned when the API is not supported for the selected domain.
          - `code` (string) **REQ** [enum=['API_NOT_SUPPORTED']] — Represents the error code indicating the cause of the failure.
Possible values:
API_NOT_SUPPORTED - The API is not supported for the selected domain.
          - `details` (object) **REQ** — Represents the error details containing additional context about the unsupported domain, including the list of domains for which the API is supported.
            - `supported_domains` (array of string) [minItems=1, maxItems=25] **REQ** — Represents the list of domain identifiers for which the API is supported.
              items: [maxLen=255]
          - `message` (string) **REQ** [enum=['api not supported']] — Represents the error message describing the cause of the failure.
Possible values:
api not supported - The API is not supported for the selected domain.
          - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response for this entry.
Possible values:
error - Indicates that the request failed because the API is not supported for the selected domain.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **403**: No permission to access this resource. Resolution: The CRM administrator must grant the required permission to the user's profile. — Schema: `NoPermissionErrorResponse` [application/json]
    > Represents the error response returned when the requesting user lacks permission to perform the requested action on a client script resource.
    schema: `NoPermissionErrorResponse`
    - `client_scripts` (array of object) [minItems=1, maxItems=1] **REQ** — Represents the list of client script error objects returned when the user lacks permission to perform the requested action.
      - `code` (string) **REQ** [enum=['NO_PERMISSION']] — Represents the error code indicating the reason for the failure.
Possible values:
NO_PERMISSION - The user does not have permission to perform the requested action on this client script resource.
      - `details` (object) **REQ** — Represents additional details about the permission error, including the specific permissions that were denied.
        - `permissions` (array of string) [minItems=1, maxItems=25] **REQ** — Represents the list of permission identifiers that were required but not granted for the requested action.
          items: [maxLen=255]
      - `message` (string) **REQ** [enum=['no permission to perform an action on this record']] — Represents the error message describing the permission denial.
Possible values:
no permission to perform an action on this record - The user does not have the required permission to perform the requested action on this resource.
      - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response for this client script operation.
Possible values:
error - Indicates that the operation failed due to insufficient permissions.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

**Scopes:** ZohoCRM.settings.client_scripts.READ
