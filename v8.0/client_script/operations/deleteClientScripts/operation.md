# DELETE /settings/client_scripts/{clientScriptId}
**Operation:** `deleteClientScripts` — Delete a Client Script
> To delete an existing client script from your Zoho CRM organization. Once deleted, the script no longer executes in the associated CRM page or module.

**Parameters:**
- `clientScriptId` (path, string, required) [maxLen=255]: Specify the unique ID of the client script.

**Responses:**

- **200**: Returns the ID of the deleted client script, confirming that the deletion operation completed successfully. — Schema: `DeleteclientscriptsResponse200` [application/json]
    > Represents the success response returned when a client script is successfully deleted. Contains the ID of the deleted client script, confirming that the deletion operation has been completed.
    schema: `DeleteclientscriptsResponse200`
    - `client_scripts` (array of object `ClientScriptsNested1`) [minItems=1, maxItems=1] **REQ** — Represents the list of deleted client scripts. Contains one object with the ID of the client script that was successfully deleted.
      schema: `ClientScriptsNested1`
      - `code` (string) **REQ** [maxLen=255] — Represents the status code of the operation result for the client script.
      - `details` (object `DetailsNested`) — Represents a nested detail object containing the unique identifier and reference identifier of a detail record.
        schema: `DetailsNested`
        - `id` (string/int64) **REQ** [maxLen=255, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the detail record.
        - `rid` (string/uuid) [maxLen=255, minLen=36, pattern=^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$] — Represents the reference identifier associated with the detail record.
      - `message` (string) [maxLen=255] — Represents the message describing the outcome of the operation on the client script.
      - `status` (string) [maxLen=255] — Represents the status of the operation performed on the client script.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **400**: The API is not supported for this user type or domain, or the client script ID provided is invalid. Resolution: The request must be made by a non-client-portal user from a supported domain with a valid client script ID. [application/json]
    > Represents a 400 Bad Request error response. Contains one of the following error variants: a `ClientPortalUserNotSupportedErrorResponse` when the API is not supported for client portal users, or a `DomainNotSupportedErrorResponse` when the API is not supported for the selected domain.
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
      - `InvalidIdFlatErrorResponse` — Represents a flat error response returned when the ID provided in the request path is invalid or does not exist.
        - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code indicating the nature of the failure.
Possible values:
INVALID_DATA - The provided client script ID in the request path is invalid or does not exist.
        - `details` (object) **REQ** — Represents an object containing additional details about the validation failure, including the index of the invalid resource path.
          - `resource_path_index` (integer/int32) **REQ** — Represents the zero-based index of the path segment containing the invalid ID, identifying which part of the request path failed validation.
        - `message` (string) **REQ** [enum=['the id given seems to be invalid', 'the given id seems to be invalid']] — Represents the error message describing the invalid ID condition.
Possible values:
the id given seems to be invalid - Indicates that the ID supplied in the request path does not match a known resource.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the response, indicating that an error occurred.
Possible values:
error - The request failed due to an invalid or non-existent ID in the path.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **403**: No permission to perform an action on this resource. Resolution: The CRM administrator must grant the required permission to the user's profile. — Schema: `NoPermissionErrorResponse` [application/json]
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

**Scopes:** ZohoCRM.settings.client_scripts.DELETE
