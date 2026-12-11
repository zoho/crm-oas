# POST /settings/client_scripts
**Operation:** `postClientScripts` — Create a Client Script
> To create a new client script in your Zoho CRM organization. Client Scripts enable developers to execute custom JavaScript logic within CRM modules to extend UI behavior, automate validations, and control field interactions during user actions such as page load, field change, or form submission.

**Schemas:**
`MandatoryFieldMissingErrorResponse`:
  > Represents the error response returned when a required field is missing from the request. Contains an error code, status, message, and details identifying the specific mandatory field that was not found.
  - `code` (string) **REQ** [enum=['MANDATORY_NOT_FOUND']] — Represents the error code indicating a mandatory field is missing from the request.
Possible values:
MANDATORY_NOT_FOUND - The request is missing a required field.
  - `details` (object) **REQ** — Represents the details of the validation error, identifying the specific mandatory field that is missing from the request.
    - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the mandatory field that is missing from the request.
    - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path to the mandatory field that is missing from the request.
  - `message` (string) **REQ** [enum=['required field not found']] — Represents the error message describing the missing mandatory field issue.
Possible values:
required field not found - A required field is absent from the request.
  - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response for this error.
Possible values:
error - The request failed due to a missing mandatory field.

**Request Body** — multipart/form-data
> The request body must contain a client_scripts array with one object.
  > The multipart/form-data request body containing the client script file and its associated metadata.
  - `metadata` (object `PostclientscriptsRequest`) — Represents the request body for creating a client script in Zoho CRM.
    schema: `PostclientscriptsRequest`
    - `client_scripts` (array of object `ClientScriptsNested`) [minItems=1, maxItems=1] — Represents the array of client script objects to include in the request.
      schema: `ClientScriptsNested`
      - `changelog` (string) [maxLen=250, nullable] — Represents the commit message describing the changes made to the client script.
      - `event_info` (object `EventInfoNested`) **REQ** — event details (Required)
        schema: `EventInfoNested`
      - `_code` (string) [maxLen=102400, nullable] — Represents the source code of the client script.
      - `name` (string) **REQ** [maxLen=30] — Represents the name of the client script.
      - `description` (string) [maxLen=250, nullable] — Represents the description of the client script.
      - `client_script_page` (object `ClientScriptPageNested`) **REQ** — pages info (Required)
        schema: `ClientScriptPageNested`
  - `code` (string/binary) — Specify the binary content of the client script file to upload.

**Responses:**

- **201**: Returns the details of the newly created client script, including its unique identifier and configuration metadata. — Schema: `PostclientscriptsResponse201` [application/json]
    > Represents the success response returned when a client script is successfully created in the CRM. Contains metadata about the newly created client script, including its unique identifier, configuration details, and creation information.
    schema: `PostclientscriptsResponse201`
    - `client_scripts` (array of object `ClientScriptsNested1`) [minItems=1, maxItems=1] **REQ** — Represents the list of client scripts created in the CRM. Contains one object with the metadata of the newly created client script, including its unique identifier, configuration details, and creation information.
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

- **400**: The request could not be processed due to invalid or missing input data, a client script limit being exceeded, a client script compilation error, selector ambiguity, or an event dependency mismatch. Resolution: The request body must include all required fields with valid values, and the API must be invoked by a supported user type and domain. [application/json]
    > Represents the error response body returned when the client script creation request cannot be processed, containing one of several error variants depending on the nature of the failure.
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
        - `client_scripts` (array of object) [minItems=1, maxItems=25] **REQ** — Represents the array of error objects returned for the client scripts in the request, where each object contains the error code, message, details, and status for the corresponding client script entry.
          oneOf:
            - `SelectorIdentifierAmbiguityErrorResponse` — Represents the error response returned when both id and api_name are provided for the same selector entity, such as a module or layout, and they refer to different entries. The API requires only one identifier to determine the target resource.
              - `code` (string) **REQ** [enum=['AMBIGUITY_DURING_PROCESSING']] — Represents the error code indicating that ambiguity was detected while processing the request.
Possible values:
AMBIGUITY_DURING_PROCESSING - Both id and api_name were provided for the same selector entity and they refer to different entries.
              - `details` (object) **REQ** — Represents the error details identifying the selector entity fields that caused the ambiguity during request processing.
                - `ambiguity_due_to` (array of object) [minItems=1, maxItems=25] **REQ** — Represents the list of selector entity fields for which conflicting identifiers were detected, causing the ambiguity error.
                  - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the selector entity field for which an identifier conflict was detected.
                  - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path to the selector entity field in the request body for which an identifier conflict was detected.
              - `message` (string) **REQ** [enum=['ambiguity while processing the request']] — Represents the error message describing the ambiguity condition encountered during request processing.
Possible values:
ambiguity while processing the request - Both id and api_name were provided for the same selector entity and they refer to different entries.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response for this error.
Possible values:
error - Indicates that the request failed due to an ambiguity conflict in the provided selector identifiers.
            - `EventDependencyMismatchErrorResponse` — Represents the error response returned when there is a dependency mismatch between related request parameters. The event name provided does not correspond to the specified event type, meaning the API validates whether the event name is supported for the given event type before creating the client script.
              - `code` (string) **REQ** [enum=['DEPENDENT_MISMATCH']] — Represents the error code indicating a dependency mismatch between the event name and the event type.
Possible values:
DEPENDENT_MISMATCH - The event name provided does not correspond to the specified event type.
              - `details` (object) **REQ** — Represents the validation details of the dependency mismatch error, including the dependent field, the dependee field, and the list of supported values for the dependent field.
                - `dependee` (object) **REQ** — Represents the dependee field whose value determines the valid options for the dependent field.
                  - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the dependee field whose value governs the allowed values for the dependent field.
                  - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path to the dependee field in the request payload.
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the dependent field that failed the dependency validation.
                - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path to the dependent field in the request payload that failed the dependency validation.
                - `supported_values` (array of string) [minItems=1, maxItems=30] **REQ** — Represents the list of valid values supported for the dependent field based on the current value of the dependee field.
                  items: [maxLen=50]
              - `message` (string) **REQ** [enum=['dependent mismatch', 'Dependent Field is not matching']] — Represents the error message describing the dependency mismatch between the event name and the event type.
Possible values:
dependent mismatch - The event name and event type pairing is invalid.
Dependent Field is not matching - The dependent field value does not match the expected value for the given dependee.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response.
Possible values:
error - Indicates that the request failed due to a dependency mismatch between the event name and the specified event type.
            - `ClientScriptLimitExceededErrorResponse` — Represents the error response returned when the maximum allowed number of client scripts for a page has been reached. The system enforces a limit of 30 client scripts per page to ensure optimal performance and manageability.
              - `code` (string) **REQ** [enum=['LIMIT_EXCEEDED']] — Represents the error code indicating the nature of the failure.
Possible values:
LIMIT_EXCEEDED - The maximum allowed number of client scripts for the page has been reached.
              - `details` (object) **REQ** — Represents additional details about the limit exceeded error, including the API name, JSON path, and the enforced limit value.
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the client script for which the limit was exceeded.
                - `limit` (integer/int32) **REQ** — Represents the maximum number of client scripts allowed per page.
                - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path in the request payload that corresponds to the field or property that triggered the limit exceeded error.
              - `message` (string) **REQ** [enum=['sorry, you have reached the client scripts limit of 30 for this page']] — Represents the error message describing the limit exceeded condition.
Possible values:
sorry, you have reached the client scripts limit of 30 for this page - Indicates that the maximum number of client scripts allowed for the page has been reached and no additional scripts can be created.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response.
Possible values:
error - Indicates that the request failed due to the client script limit being exceeded.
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
            - `MandatoryFieldMissingErrorResponse` — Represents the error response returned when a required field is missing from the request. Contains an error code, status, message, and details identifying the specific mandatory field that was not found.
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
            - `InvalidRequestDataErrorResponse` — Represents the error response returned when the request contains invalid data, including the error code, status, message, and validation details such as the field API name, JSON path, and regex pattern associated with the invalid value.
              - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code indicating the type of error that occurred.
Possible values:
INVALID_DATA - The request contains invalid data.
              - `details` (object) **REQ** — Represents additional details about the validation error, including the field API name, JSON path, and regex pattern associated with the invalid data.
                - `regex` (string) **REQ** [maxLen=255] — Represents the regular expression pattern that the invalid field value failed to match.
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field for which the validation error occurred.
                - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path of the field or value in the request payload that caused the validation error.
              - `message` (string) **REQ** [enum=['Invalid data', 'invalid data']] — Represents the error message describing the invalid data issue.
Possible values:
Invalid data - The request data is invalid.
invalid data - The request data is invalid.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response for this error.
Possible values:
error - Indicates that the request failed due to invalid data.
            - `ExpectedFieldMissingErrorResponse` — Represents the error response returned when a required field is missing from the request, identified by the EXPECTED_FIELD_MISSING error code.
              - `code` (string) **REQ** [enum=['EXPECTED_FIELD_MISSING']] — Represents the error code indicating that a required field is missing from the request.
Possible values:
EXPECTED_FIELD_MISSING - A required field was not included in the request.
              - `details` (object) **REQ** — Represents the details of the validation error, including the list of fields that were expected but missing from the request.
                - `expected_fields` (array of object) [minItems=1, maxItems=25] **REQ** — Represents the list of required fields that were missing from the request.
                  - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the required field that was missing from the request.
                  - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path of the required field that was missing from the request.
              - `message` (string) **REQ** [enum=[3 values]] — Represents the error message describing the missing required field condition.
Possible values:
One of the required fields is missing - A required field was not provided in the request.
Specify atleast one field - At least one required field must be included in the request.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response.
Possible values:
error - Indicates that the request failed due to a missing required field.
            - `DependentFieldMissingErrorResponse` — Represents the error response returned when a required dependent field is missing from the request.
              - `code` (string) **REQ** [enum=['DEPENDENT_FIELD_MISSING']] — Represents the error code indicating that a required dependent field is missing from the request.
Possible values:
DEPENDENT_FIELD_MISSING - The request is missing a required dependent field.
              - `details` (object) **REQ** — Represents the details of the error, including the API name and JSON path of the missing dependent field and its dependee field.
                - `dependee` (object) **REQ** — Represents the details of the dependee field on which the missing field depends, including its API name and JSON path.
                  - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the dependee field on which the missing field depends.
                  - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path of the dependee field within the request payload.
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field that is missing from the request.
                - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path of the missing field within the request payload.
              - `message` (string) **REQ** [enum=['Dependent field is missing', 'Dependent Field missing']] — Represents the error message describing the missing dependent field.
Possible values:
Dependent field is missing - A required dependent field was not included in the request.
Dependent Field missing - A required dependent field was not included in the request.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API request.
Possible values:
error - The request failed due to a missing dependent field.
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
            - `CustomButtonEventNotSupportedErrorResponse` — Represents the error response returned when the custom_button event type is used outside the composite API endpoint, where it is not supported.
              - `code` (string) **REQ** [enum=['NOT_SUPPORTED']] — Represents the error code indicating the request is not supported.
Possible values:
NOT_SUPPORTED - The custom_button event type is used outside the composite API, where it is not supported.
              - `details` (object) **REQ** — Represents the error details identifying the field and location in the request that caused the unsupported event type error.
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field or resource associated with the unsupported custom_button event type.
                - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path to the field in the request payload that triggered the unsupported custom_button event type error.
              - `message` (string) **REQ** [enum=[1 values]] — Represents the error message describing why the request failed.
Possible values:
client script with custom_button event type is only supported in composite api - The custom_button event type is not supported outside the composite API endpoint.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response.
Possible values:
error - Indicates that the request failed due to the custom_button event type being used outside the composite API.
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
      - `MandatoryFieldMissingErrorResponse` — Represents the error response returned when a required field is missing from the request. Contains an error code, status, message, and details identifying the specific mandatory field that was not found.
      - `InvalidRequestErrorResponse` — Represents the error response returned when the request cannot be processed due to an invalid method, parameter, or parameter value.
        - `code` (string) **REQ** [enum=['INVALID_REQUEST']] — Represents the error code identifying the type of invalid request error.
Possible values:
INVALID_REQUEST - The request could not be processed due to an invalid method, parameter, or parameter value.
        - `details` (object) **REQ** — Represents additional details about the invalid request error, providing context about the specific issue encountered.
        - `message` (string) **REQ** [maxLen=300] — Represents the error message describing why the request was considered invalid.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the response, indicating an error condition.
Possible values:
error - The request was not processed successfully due to an invalid method, parameter, or parameter value.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **403**: No permission to perform this action on the client script. Resolution: The CRM administrator must grant the required permission to the user's profile. — Schema: `NoPermissionErrorResponse` [application/json]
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

**Scopes:** ZohoCRM.settings.client_scripts.CREATE
