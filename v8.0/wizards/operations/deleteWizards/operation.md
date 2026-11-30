# DELETE /settings/wizards/{id}
**Operation:** `deleteWizards` — Delete a Wizard
> To delete a specific wizard configuration from your Zoho CRM organization.

**Parameters:**
- `id` (path, string/int64, required) [maxLen=19, minLen=1, pattern=^[0-9]+$]: Specify the unique ID of the wizard to retrieve or delete.

**Responses:**

- **200**: Returns the result of the wizard delete operation, including the status, result code, and the ID of the deleted wizard. [application/json]
    > Represents the response returned when a wizard is deleted successfully.
    - `wizards` (array of object) [maxItems=1] **REQ** — Represents the list of delete operation results, containing one entry for the deleted wizard.
      - `status` (string) **REQ** [maxLen=7, enum=['success']] — Indicates the status of the delete operation.
Possible values:
success - The wizard was deleted successfully.
      - `code` (string) **REQ** [maxLen=7, enum=['SUCCESS']] — Represents the result code for the delete operation.
Possible values:
SUCCESS - The wizard was deleted successfully.
      - `message` (string) **REQ** [maxLen=255] — Represents the message describing the result of the delete operation.
      - `details` (object) **REQ** — Represents additional information about the deleted wizard, including its unique ID.
        - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique ID of the deleted wizard.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **400**: The provided wizard ID is not a valid identifier. Resolution: The wizard ID in the request URL must be a valid numeric identifier. [application/json]
    > Represents the error response returned when the wizard ID provided in the delete request is invalid.
    - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code returned when the wizard ID in the request is invalid.
Possible values:
INVALID_DATA - The provided wizard ID is not a valid identifier.
    - `details` (object) **REQ** — Represents additional information about the invalid wizard ID error, including the index of the path segment that caused the failure.
      - `resource_path_index` (integer/int32) **REQ** — Represents the zero-based index of the URL path segment that contains the invalid wizard ID.
    - `message` (string) **REQ** [maxLen=255] — Represents the error message describing why the wizard ID is invalid.
    - `status` (string) **REQ** [enum=['error']] — Indicates the outcome of the delete request when the wizard ID is invalid.
Possible values:
error - The delete operation failed due to an invalid wizard ID.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **401**: The access token does not include the required scope, or the OAuth token provided is invalid or has expired. Resolution: A new access token must be generated with the required scope for this API, or a valid, unexpired OAuth token must be used. [application/json]
    > Represents the error response returned when authentication credentials are missing or invalid. Contains one of two variants: an OAuth scope mismatch error or an invalid token error.
    oneOf:
        - `code` (string) **REQ** [enum=['OAUTH_SCOPE_MISMATCH']] — Represents the error code for this 401 response variant.
Possible values:
OAUTH_SCOPE_MISMATCH - The access token does not include the required scope to access this URL.
        - `details` (object) **REQ** — Represents the details object for this error response. No additional details are provided for this error.
        - `message` (string) **REQ** [maxLen=255] — Represents the error message describing the authentication failure.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the response.
Possible values:
error - Indicates that the request failed due to an authentication error.
        - `code` (string) **REQ** [enum=['INVALID_TOKEN']] — Represents the error code for this 401 response variant.
Possible values:
INVALID_TOKEN - The OAuth token provided is invalid or has expired.
        - `details` (object) **REQ** — Represents the details object for this error response. No additional details are provided for this error.
        - `message` (string) **REQ** [maxLen=255] — Represents the error message describing the authentication failure.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the response.
Possible values:
error - Indicates that the request failed due to an authentication error.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **403**: Permission denied to delete the wizard. Resolution: The CRM administrator must grant the required permission to the user's profile. [application/json]
    > Represents the error response returned when the user lacks the required permission to delete the wizard.
    - `code` (string) **REQ** [enum=['NO_PERMISSION']] — Represents the error code returned when the request is denied due to insufficient permissions.
Possible values:
NO_PERMISSION - Permission denied to delete the wizard.
    - `details` (object) **REQ** — Represents additional details about the permissions required to perform this operation.
      - `permissions` (array of string) [maxItems=50] **REQ** — Represents the list of CRM permissions required to perform the delete operation on the wizard.
        items: [maxLen=255]
    - `message` (string) **REQ** [maxLen=255] — Represents the error message describing the reason permission was denied.
    - `status` (string) **REQ** [enum=['error']] — Represents the status of the response.
Possible values:
error - Indicates that the request failed due to a permission error.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **404**: The request URL does not match a valid endpoint pattern. Resolution: The URL used in the request must be a valid endpoint pattern. [application/json]
    > Represents the error response returned when the request URL does not match a valid endpoint pattern.
    oneOf:
        - `status` (string) **REQ** [enum=['error']] — Indicates the status of the response. Possible values:
error - The request failed due to an invalid URL pattern.
        - `code` (string) **REQ** [enum=['INVALID_URL_PATTERN']] — Represents the error code returned when the request URL does not match a valid endpoint pattern.
Possible values:
INVALID_URL_PATTERN - The URL pattern used in the request is not valid.
        - `message` (string) **REQ** [maxLen=255] — Represents the error message describing why the request failed.
        - `details` (object) **REQ** — Represents additional information about the error, if available.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

**Scopes:** ZohoCRM.settings.wizards.DELETE
