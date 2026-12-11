# GET /settings/client_scripts/{clientScriptId}/code
**Operation:** `getClientScriptCode` — Download Client Script Code
> To download the source code of a client script in your Zoho CRM organization using its client script ID.

**Parameters:**
- `clientScriptId` (path, string, required) [maxLen=255]: Specify the unique ID of the client script.

**Responses:**

- **200**: Returns the client script source code as a downloadable JavaScript file. [application/javascript]
    > Represents the client script source code returned as a binary JavaScript file.
    type: string/binary — Represents the client script source code returned as a binary JavaScript file.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **400**: The API is not supported for this user type or domain, or the client script ID provided is invalid. Resolution: The request must be made by a non-client-portal user from a supported domain with a valid client script ID. [application/json]
    > Represents the error response body returned when the request cannot be processed. Contains a oneOf structure that resolves to either a ClientPortalUserNotSupportedErrorResponse, when the API is not supported for client portal users, or a DomainNotSupportedErrorResponse, when the API is not supported for the selected domain.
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
      - `InvalidClientScriptIdForCodeDownloadErrorResponse` — Represents the error response returned when the code download action is invoked with an invalid client script ID.
        - `client_scripts` (array of object) [minItems=1, maxItems=1] **REQ** — Represents the list of client script error entries returned when the download action is invoked with an invalid client script ID.
          - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code indicating the nature of the failure.
Possible values:
INVALID_DATA - The client script ID supplied to the download action is invalid.
          - `details` (object) **REQ** — Represents the error details providing additional context about the invalid client script ID that caused the failure.
            - `resource_path_index` (integer/int32) **REQ** — Represents the index of the resource path entry in the request that contains the invalid client script ID.
          - `message` (string) **REQ** [enum=['invalid data']] — Represents the error message describing the reason for the failure.
Possible values:
invalid data - The client script ID provided for the code download action is not valid.
          - `status` (string) **REQ** [enum=['error']] — Represents the status of the client script code download request.
Possible values:
error - The request failed because the provided client script ID is invalid.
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

- **403**: No permission to perform an action on this resource. Resolution: The CRM administrator must grant the required permission to the user's profile. — Schema: `NoPermissionFlatErrorResponse` [application/json]
    > Represents a flat error response returned when the requesting user lacks permission to access or perform an action on the resource.
    schema: `NoPermissionFlatErrorResponse`
    - `code` (string) **REQ** [enum=['NO_PERMISSION']] — Represents the error code indicating the type of permission failure.
Possible values:
NO_PERMISSION - The requesting user does not have permission to perform the action on this resource.
    - `details` (object) **REQ** — Represents an object containing additional details about the permission error, including the permissions associated with the failure.
      - `permissions` (array of string) [minItems=1, maxItems=25] **REQ** — Represents the list of permission identifiers associated with the access failure for the requested resource.
        items: [maxLen=255]
    - `message` (string) **REQ** [enum=['no permission to perform an action on this record']] — Represents the error message describing the permission failure.
Possible values:
no permission to perform an action on this record - The requesting user does not have the required permission to perform the action on the specified record.
    - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response.
Possible values:
error - Indicates that the request failed due to a permission error.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

**Scopes:** ZohoCRM.settings.client_scripts.READ
