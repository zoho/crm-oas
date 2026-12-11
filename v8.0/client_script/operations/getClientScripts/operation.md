# GET /settings/client_scripts
**Operation:** `getClientScripts` — Get Client Script
> To retrieve the list of client scripts configured for a specific page in your Zoho CRM organization. A page represents a particular UI context in CRM, such as a module detail page, create page, edit page, or canvas page, where client scripts are executed. Using the provided page identifier, this operation returns all client scripts associated with that page, along with their configuration details such as script name, module, event information, and other metadata.

**Parameters:**
- `client_script_page_id` (query, string, required) [maxLen=100]: Specify the unique ID of the client script page for which you want to retrieve client scripts.

**Responses:**

- **200**: Returns the list of client scripts configured for the specified page, along with their details such as script identifier, name, associated module, event information, status, and other configuration metadata. — Schema: `GetclientscriptsResponse200` [application/json]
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

- **400**: The request cannot be processed due to an unsupported user type, unsupported domain, invalid page identifier, or a missing required parameter. Resolution: The request must include a valid client_script_page_id value, and the API must be accessed from a supported domain using a supported user account type. [application/json]
    > Represents the error response returned when the request cannot be processed. Contains one of the following error structures:
Possible values:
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
      - `InvalidClientScriptPageIdErrorResponse` — Represents the error response returned when the provided client script page ID is invalid.
        - `client_scripts` (array of object) [minItems=1, maxItems=1] **REQ** — Represents the list of error objects returned when the client script page ID is invalid.
          - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code indicating the nature of the failure.
Possible values:
INVALID_DATA - The provided client script page ID is invalid.
          - `details` (object) **REQ** — Represents an object containing additional details about the invalid parameter that caused the error.
            - `param_name` (string) **REQ** [maxLen=255] — Represents the name of the parameter that contains the invalid value.
          - `message` (string) **REQ** [enum=['the id given seems to be invalid']] — Represents the error message describing the cause of the failure.
Possible values:
the id given seems to be invalid - The provided client script page ID does not correspond to a valid page.
          - `status` (string) **REQ** [enum=['error']] — Represents the status of the API request.
Possible values:
error - The request failed due to an invalid client script page ID.
      - `RequiredParameterMissingErrorResponse` — Represents the error response returned when a required parameter is missing from the request.
        - `client_scripts` (array of object) [minItems=1, maxItems=1] **REQ** — Represents the list of error objects returned when a required parameter is missing from the request.
          - `code` (string) **REQ** [enum=['REQUIRED_PARAM_MISSING']] — Represents the error code identifying the type of error.
Possible values:
REQUIRED_PARAM_MISSING - One of the expected parameters is missing from the request.
          - `details` (object) **REQ** — Represents the additional details about the missing parameter, including the name of the parameter that caused the error.
            - `param_name` (string) **REQ** [maxLen=255] — Represents the name of the required parameter that is missing from the request.
          - `message` (string) **REQ** [enum=['One of the expected parameters is missing']] — Represents the error message describing the issue.
Possible values:
One of the expected parameters is missing - Indicates that a required parameter was not included in the request.
          - `status` (string) **REQ** [enum=['error']] — Represents the status of the response for this error entry.
Possible values:
error - Indicates that the request failed due to a missing required parameter.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **403**: No permission to perform an action on this resource. Resolution: The CRM administrator must grant the required permission to the profile of the user. — Schema: `NoPermissionErrorResponse` [application/json]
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
