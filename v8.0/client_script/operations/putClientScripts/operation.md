# PUT /settings/client_scripts/{clientScriptId}
**Operation:** `putClientScripts` — Update a Client Script
> To update the configuration of an existing client script in your Zoho CRM organization, including properties such as the script name, source code, and status.

**Parameters:**
- `clientScriptId` (path, string, required) [maxLen=255]: Specify the unique ID of the client script.

**Request Body** (required) — multipart/form-data
> The request body must contain a metadata object with a client_scripts array containing one object.
  > The request body must contain a metadata object with a client_scripts array containing one object.
  - `metadata` (object `PutclientscriptsRequest`) — Represents the request body for updating an existing client script in Zoho CRM, containing the client_scripts array with the script object to update.
    schema: `PutclientscriptsRequest`
    - `client_scripts` (array of object `ClientScriptsNestedV2`) [minItems=1, maxItems=1] — Represents the array of client script objects to update. The array must contain exactly one object.
      schema: `ClientScriptsNestedV2`
      - `name` (string) **REQ** [maxLen=30, nullable] — Represents the name of the client script.
      - `changelog` (string) [maxLen=250, nullable] — Represents the commit message describing the changes made in this version of the client script.
      - `description` (string) [maxLen=250, nullable] — Represents a brief description of the client script and its purpose.
      - `state` (string) [maxLen=8, enum=['active', 'inactive'], nullable] — Represents the current activation state of the client script.
Possible values:
active - The client script is enabled and executes on the associated CRM page.
inactive - The client script is disabled and does not execute.
      - `_code` (string) [maxLen=102400, nullable] — Represents the JavaScript source code of the client script.
  - `code` (string/binary) — Specify the JavaScript file to upload as the source code for client script.

**Responses:**

- **200**: Returns the metadata of the updated client script, including its unique identifier and confirmation of the update operation. — Schema: `PutclientscriptsResponse200` [application/json]
    > Represents the success response returned when a client script is successfully updated. Contains the metadata of the updated client script, including its unique identifier, which can be used for subsequent retrieve, update, or delete operations.
    schema: `PutclientscriptsResponse200`
    - `client_scripts` (array of object `ClientScriptsNested1`) [minItems=1, maxItems=1] **REQ** — Represents the list of client scripts updated in the operation. Contains exactly one client script object with the metadata of the updated script, including its unique identifier.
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

- **400**: The client script update request cannot be processed due to a validation failure. Resolution: The request must be corrected to address the specific validation error returned in the response, such as an unsupported API call for client portal users, an unsupported domain, an invalid client script ID, or an invalid data type. [application/json]
    > Represents a 400 Bad Request error response returned when the client script update request cannot be processed. The response conforms to one of several error schemas depending on the specific validation failure encountered.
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
      - `InvalidClientScriptIdErrorResponse` — Represents the error response returned when the provided client script ID is invalid or does not exist in Zoho CRM, and the update operation cannot be performed.
        - `client_scripts` (array of object) [minItems=1, maxItems=1] **REQ** — Represents the list of client script error objects returned when the provided client script ID is invalid.
          - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code indicating the nature of the failure.
Possible values:
INVALID_DATA - The provided client script ID is invalid or does not exist in the CRM system.
          - `details` (object) **REQ** — Represents an object containing additional details about the invalid client script ID error, including the index of the resource path where the error occurred.
            - `resource_path_index` (integer/int32) **REQ** — Represents the index position in the request's resource path array where the invalid client script ID was supplied.
          - `message` (string) **REQ** [enum=['the given id seems to be invalid', 'the id given seems to be invalid']] — Represents the error message describing why the client script ID is invalid.
Possible values:
the id given seems to be invalid - The client script ID supplied in the request does not match any existing record.
          - `status` (string) **REQ** [enum=['error']] — Represents the status of the client script update operation.
Possible values:
error - The operation failed because the provided client script ID is invalid or does not exist.
      - `InvalidMetadataTypeErrorResponse` — Represents the error response returned when a metadata field value is provided with an invalid data type in the request.
        - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code indicating the nature of the failure.
Possible values:
INVALID_DATA - The metadata field value provided is of an invalid data type.
        - `details` (object) **REQ** — Represents an object containing additional validation details about the invalid metadata type, including the affected field's API name, its JSON path, and the expected data type.
          - `expected_data_type` (string) **REQ** [maxLen=255] — Represents the data type that was expected for the metadata field identified in the error.
          - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the metadata field for which an invalid data type was provided.
          - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path of the metadata field in the request body for which the invalid data type was detected.
        - `message` (string) **REQ** [enum=['invalid data']] — Represents the error message describing the invalid metadata type issue.
Possible values:
invalid data - The value provided for the metadata field does not match the expected data type.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response.
Possible values:
error - Indicates that the request failed due to an invalid metadata data type.
      - `ExpectedParameterMissingErrorResponse` — Represents the error response returned when a required parameter is missing from the request body.
        - `client_scripts` (array of object) [minItems=1, maxItems=1] **REQ** — Represents the list of error objects returned when a required parameter is missing from the request.
          - `code` (string) **REQ** [enum=['EXPECTED_PARAM_MISSING']] — Represents the error code identifying the type of error that occurred.
Possible values:
EXPECTED_PARAM_MISSING - Indicates that a required parameter is missing from the request.
          - `details` (object) **REQ** — Represents the details of the error, including the names of the parameters that are missing from the request.
            - `param_names` (array of string) [minItems=1, maxItems=25] **REQ** — Represents the list of parameter names that are missing from the request.
              items: [maxLen=255]
          - `message` (string) **REQ** [enum=[2 values]] — Represents the error message describing the missing parameter issue.
Possible values:
One of the expected parameters is missing - Indicates that one or more required parameters were not included in the request.
          - `status` (string) **REQ** [enum=['error']] — Represents the status of the response for this error entry.
Possible values:
error - Indicates that the request failed due to a missing required parameter.
        - `client_scripts` (array of object) [minItems=1, maxItems=25] **REQ** — Represents the list of error objects returned for the client script update request, where each object describes a specific validation failure.
          oneOf:
            - `ClientScriptCompilationErrorResponse` — Represents the error response returned when a client script fails to compile due to one or more code errors.
              - `code` (string) **REQ** [enum=['COMPILATION_ERROR']] — Represents the error code indicating the type of failure that occurred.
Possible values:
COMPILATION_ERROR - The client script code contains compilation errors and could not be processed.
              - `details` (object) **REQ** — Represents the details of the compilation failure, including the API name of the script, the JSON path to the error location, and a list of individual compilation errors.
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the client script that failed compilation.
                - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path to the location within the client script payload where the compilation error was detected.
                - `errors` (array of object) [minItems=1, maxItems=25] **REQ** — Represents the list of individual compilation errors encountered in the client script code.
                  - `line` (integer/int32) **REQ** — Represents the line number in the client script code at which the compilation error was detected.
                  - `index` (integer/int32) **REQ** — Represents the character index within the line at which the compilation error was detected.
                  - `message` (string) **REQ** [maxLen=255] — Represents the description of the compilation error at the specified location in the client script code.
              - `message` (string) **REQ** [enum=['client script compilation failed']] — Represents the error message describing the nature of the failure.
Possible values:
client script compilation failed - The client script code could not be compiled due to one or more errors.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the error response.
Possible values:
error - Indicates that the request failed due to a compilation error in the client script.
            - `InvalidDataTypeErrorResponse` — Represents the error response returned when a field value in the request does not match the expected data type.
              - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code indicating an invalid data type was provided in the request.
Possible values:
INVALID_DATA - The value provided for a field does not match the expected data type.
              - `details` (object) **REQ** — Represents an object containing additional details about the invalid data type error, including the field API name, the JSON path, the expected data type, and any supported values.
                - `expected_data_type` (string) **REQ** [maxLen=255] — Represents the data type that was expected for the field that caused the invalid data type error.
                - `maximum_length` (integer/int32) — Represents the maximum allowed length for the field that caused the invalid data type error.
                - `supported_values` (array of string) [minItems=1, maxItems=25] — Represents the list of valid values supported for the field that caused the invalid data type error.
                  items: [maxLen=255]
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field for which the invalid data type error was encountered.
                - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path of the field in the request payload for which the invalid data type error was encountered.
              - `message` (string) **REQ** [enum=['Invalid data type', 'invalid data']] — Represents the error message describing the invalid data type issue.
Possible values:
Invalid data type - The value provided does not match the expected data type for the field.
invalid data - The data supplied in the request is invalid.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response for an invalid data type error.
Possible values:
error - Indicates that the request failed due to an invalid data type.
            - `InvalidPayloadDataErrorResponse` — Represents the error response returned when the request payload contains invalid data, including the error code, status, message, and validation details such as the affected field's API name, JSON path, and any applicable constraints or supported values.
              - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code for the invalid data error.
Possible values:
INVALID_DATA - The request payload contains invalid data.
              - `details` (object) **REQ** — Represents the details of the validation error, including the affected field, its JSON path, and any applicable constraints or supported values.
                - `maximum_length` (integer/int32) **REQ** — Represents the maximum allowed length for the field that failed validation.
                - `supported_values` (array of string) [minItems=1, maxItems=25] — Represents the list of valid values for the field that failed validation.
                  items: [maxLen=255]
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field that failed validation.
                - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path of the field in the request payload that failed validation.
              - `message` (string) **REQ** [enum=['Invalid data', 'invalid data']] — Represents the error message describing the invalid data issue.
Possible values:
Invalid data - The request payload contains invalid data.
invalid data - The request payload contains invalid data.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response for this error.
Possible values:
error - Indicates that the request failed due to invalid data in the payload.
            - `InvalidFieldDataErrorResponse` — Represents the error response returned when the request contains one or more field values that are invalid or not accepted by the API.
              - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code indicating the type of validation failure.
Possible values:
INVALID_DATA - The request contains one or more field values that are invalid or not accepted by the API.
              - `details` (object) **REQ** — Represents an object containing additional details about the invalid field data, including the field API name, JSON path, and the list of supported values.
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field for which the invalid data error was raised.
                - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path to the field in the request payload for which the invalid data error was raised.
                - `supported_values` (array of string) [minItems=1, maxItems=25] **REQ** — Represents the list of valid values accepted for the field that triggered the invalid data error.
                  items: [maxLen=255]
              - `message` (string) **REQ** [enum=['Invalid data', 'invalid data']] — Represents the error message describing the invalid data condition.
Possible values:
Invalid data - The request contains one or more field values that are invalid.
invalid data - The request contains one or more field values that are invalid.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response for this error.
Possible values:
error - Indicates that the request failed due to invalid field data.
            - `InvalidSelectorIdentifierErrorResponse` — Represents an INVALID_DATA error response returned when a selector identifier, such as a module ID, layout ID, or definition, does not exist or is invalid. The details object contains only the api_name and json_path of the invalid identifier, without supported values.
              - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code indicating the nature of the failure.
Possible values:
INVALID_DATA - The selector identifier (such as a module ID, layout ID, or definition) does not exist or is invalid.
              - `details` (object) **REQ** — Represents the error details containing the API name and JSON path of the invalid or non-existent selector identifier.
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field or selector that failed validation.
                - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path to the field or selector in the request payload that caused the validation error.
              - `message` (string) **REQ** [maxLen=500] — Represents the error message describing why the selector identifier is invalid or does not exist.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response.
Possible values:
error - Indicates the request failed due to an invalid or non-existent selector identifier.
      - `ClientScriptCompilationValidationErrorResponse` — Represents the error response returned when a client script fails to compile, including the error code, status, message, and a list of individual compilation errors with line and index details.
        - `code` (string) **REQ** [enum=['COMPILATION_ERROR']] — Represents the error code indicating the type of failure that occurred.
Possible values:
COMPILATION_ERROR - The client script could not be compiled due to syntax or code errors.
        - `details` (object) **REQ** — Represents the error details associated with the compilation failure, including the parameter name and a list of individual compilation errors.
          - `param_name` (string) **REQ** [maxLen=255] — Represents the name of the parameter in the request that contains the client script code with compilation errors.
          - `errors` (array of object) [minItems=1, maxItems=25] **REQ** — Represents the list of compilation errors identified in the client script code.
            - `line` (integer/int32) **REQ** — Represents the line number in the client script code at which the compilation error was detected.
            - `index` (integer/int32) **REQ** — Represents the character position (zero-based index) within the line at which the compilation error was detected.
            - `message` (string) **REQ** [maxLen=255] — Represents the error message describing the specific compilation error detected at the corresponding line and index.
        - `message` (string) **REQ** [enum=['client script compilation failed']] — Represents the error message describing the failure reason.
Possible values:
client script compilation failed - The submitted client script could not be compiled.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response.
Possible values:
error - The request failed due to a compilation error in the client script.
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
      - `ExpectedParamMissingFlatErrorResponse` — Represents a flat error response returned when one or more expected request parameters are missing from the API call.
        - `code` (string) **REQ** [enum=['EXPECTED_PARAM_MISSING']] — Represents the error code indicating that an expected request parameter is missing.
Possible values:
EXPECTED_PARAM_MISSING - The request is missing one or more required parameters.
        - `details` (object) **REQ** — Represents the error details object containing information about the missing parameters.
          - `param_names` (array of string) [minItems=1, maxItems=25] **REQ** — Represents the list of parameter names that are missing from the request.
            items: [maxLen=255]
        - `message` (string) **REQ** [enum=[2 values]] — Represents the error message describing the missing parameter condition.
Possible values:
One of the expected parameters is missing - Indicates that at least one required parameter was not included in the request.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the response, indicating that an error occurred.
Possible values:
error - The request failed due to a missing expected parameter.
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

- **415**: The uploaded file has an unsupported extension. Resolution: The file uploaded as the client script source code must use a supported file extension. — Schema: `InvalidFileExtensionErrorResponse` [application/json]
    > Represents the error response returned when the uploaded file has an unsupported extension.
    schema: `InvalidFileExtensionErrorResponse`
    - `code` (string) **REQ** [enum=['INVALID_FILE_EXTENSION']] — Represents the error code indicating the uploaded file has an unsupported extension.
Possible values:
INVALID_FILE_EXTENSION - The uploaded file has an unsupported extension.
    - `details` (object) **REQ** — Represents additional details about the invalid file extension error.
    - `message` (string) **REQ** [maxLen=300] — Represents the error message describing why the uploaded file extension is not supported.
    - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response for an invalid file extension error.
Possible values:
error - Indicates the request failed due to an unsupported file extension.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

**Scopes:** ZohoCRM.settings.client_scripts.UPDATE
