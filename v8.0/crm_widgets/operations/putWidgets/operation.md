# PUT /settings/widgets/{widgetIdentifier}
**Operation:** `putWidgets` — Update Widget Configuration
> To update the configuration of an existing widget in your Zoho CRM organization, identified by its API name or system-generated ID. Editable properties include the widget name, description, hosting details, and mobile compatibility settings.

**Parameters:**
- `widgetIdentifier` (path, string, required) [maxLen=255]: Specify the unique identifier of the widget. This can be either the widget's numeric ID or its API name.

**Request Body** — multipart/form-data
> The request body must contain a multipart/form-data payload with a code field for the widget ZIP file binary content and a metadata field containing the widget configuration as a JSON string.
  > Represents the multipart form data payload for uploading a widget ZIP file, including the binary file content and the associated widget metadata.
  - `code` (string/binary) — Specify the binary content of the widget ZIP file to be uploaded.
  - `metadata` (object `WidgetMutateBatchPayload`) — JSON string containing the metadata of the widget package being uploaded. This should include details such as widget name, type, hosting information, and other relevant configuration parameters.
    schema: `WidgetMutateBatchPayload`
    - `widgets` (array of object `WidgetEditableConfigAlt`) [maxItems=1] **REQ** — Specify the array of widget configuration objects to update. The array must contain one object.
      schema: `WidgetEditableConfigAlt`
      - `api_name` (string) [maxLen=23, pattern=^(?!.*__)(?!_)(?!.*_$)[a-zA-Z][a-zA-Z0-9_]*$, nullable] — Represents the unique API identifier for the widget.
      - `hosting` (object `WidgetHostingMutableAlt`) — Contains configuration related to widget hosting.
        schema: `WidgetHostingMutableAlt`
      - `name` (string) [maxLen=30, pattern=^([^!-,/:\-@\[\-^`{-~]+)$, nullable] — Represents the display name of the widget.
      - `description` (string) [maxLen=250, nullable] — Represents a short description explaining the purpose of the widget.
      - `mobile_compatible` (boolean) [nullable] — Indicates whether the widget supports mobile devices.
Possible values:
true - The widget is compatible with mobile devices.
false - The widget is not compatible with mobile devices.
      - `state` (string) [enum=['active', 'inactive'], nullable] — Represents the status of the widget.
Possible values:
active - The widget is active and available for use.
inactive - The widget is inactive and not available for use.
      - `type` (string) [maxLen=6, nullable] — Represents the type and placement of the widget within the CRM interface.

**Responses:**

- **200**: Returns the result of the widget update operation, including a widgets array with one object containing the operation code, status message, and the API name and ID of the updated widget. — Schema: `WidgetModificationResponse` [application/json]
    > Represents the response returned after a widget update operation, containing per-item operation results including the status code, message, and details for the affected widget.
    schema: `WidgetModificationResponse`
    - `widgets` (array of object `WidgetOperationResult`) [maxItems=1] — Represents the list of widget operation results returned after the update. Each item in the array contains the status code, message, and details referencing the affected widget.
      schema: `WidgetOperationResult`
      - `code` (string) [maxLen=255] — Represents the status code indicating the outcome of the widget operation.
      - `details` (object `WidgetReferenceDetails`) — Represents a widget reference identifying a widget created or affected by an operation, using its ID and API name.
        schema: `WidgetReferenceDetails`
        - `api_name` (string) [maxLen=255] — Represents the API name of the widget created or affected by the operation.
        - `id` (string) [maxLen=255] — Represents the unique identifier of the widget created or affected by the operation.
      - `message` (string) [maxLen=255] — Represents the message describing the result of the widget operation.
      - `status` (string) [maxLen=255] — Represents the status of the widget operation, indicating whether it succeeded or failed.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **400**: The request contains invalid or missing widget configuration data. Resolution: The request body must include all required fields with valid values, and the metadata parameter must be a valid JSON string. [application/json]
    > Represents the error response body returned when the widget update request fails validation. Contains a widgets array with one or more error objects, each describing a validation failure for the submitted widget.
    oneOf:
        - `widgets` (array of object) [maxItems=25] **REQ** — Represents the array of error objects returned for each widget that failed validation in the request.
          oneOf:
            - `InvalidWidgetTypeRequestError` — Represents the error response returned when the type field in the request body contains an unsupported value. Contains the error code, message, status, and validation details identifying the invalid field and its supported values.
              - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code identifying the type of validation failure.
Possible values:
INVALID_DATA - The value provided for the type field is not supported.
              - `details` (object) **REQ** — Represents the validation details associated with the error, including the field API name, JSON path, and the list of supported values for the type field.
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field for which the invalid value was supplied.
                - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path to the field in the request body that contains the unsupported value.
                - `supported_values` (array of string) [maxItems=25] **REQ** — Represents the list of valid values accepted for the type field in the request body.
                  items: [maxLen=255]
              - `message` (string) **REQ** [enum=['the given value is invalid', 'invalid data']] — Represents the error message describing the validation failure.
Possible values:
the given value is invalid - The value supplied for the type field is not a recognized widget type.
invalid data - The request body contains data that does not meet the required format or constraints.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the response.
Possible values:
error - Indicates that the request failed due to an invalid widget type value.
            - `DuplicateWidgetApiNameError` — Represents the error response returned when the provided API name already exists in the CRM organization. Contains the error code, status, message, and contextual details identifying the conflicting API name and its location in the request.
              - `code` (string) **REQ** [enum=['DUPLICATE_DATA']] — Represents the error code indicating the type of failure.
Possible values:
DUPLICATE_DATA - The provided API name already exists in the Zoho CRM organization.
              - `details` (object) **REQ** — Represents an object containing contextual details about the duplicate API name error, including the conflicting API name and its location in the request.
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the widget that caused the duplicate data error.
                - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path to the field in the request payload where the duplicate API name was detected.
              - `message` (string) **REQ** [enum=['api name already exists']] — Represents the error message describing the reason for the failure.
Possible values:
api name already exists - The API name provided in the request is already in use by another widget.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response.
Possible values:
error - Indicates that the request failed due to a duplicate API name.
            - `WidgetPackageMissingError` — Represents the error response returned when internal Zoho hosting requires a widget package but no code file is provided in the request.
              - `code` (string) **REQ** [enum=['DEPENDENT_FILE_MISSING']] — Represents the error code indicating the nature of the failure.
Possible values:
DEPENDENT_FILE_MISSING - The required widget code package file is missing from the request.
              - `details` (object) **REQ** — Represents additional details about the missing dependent file, including information about the affected parameter and its dependee.
                - `dependee` (object) **REQ** — Represents the widget field or component that depends on the missing code file, identified by its API name and JSON path.
                  - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the dependent widget component for which the code file is missing.
                  - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path to the dependent widget component for which the code file is missing.
                - `param_name` (string) **REQ** [maxLen=255] — Represents the name of the request parameter for which the dependent code file is missing.
              - `message` (string) **REQ** [enum=['dependent code is missing']] — Represents the error message describing the nature of the failure.
Possible values:
dependent code is missing - The widget code package required for internal hosting was not provided in the request.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response.
Possible values:
error - Indicates that the request failed due to a missing widget code package.
            - `HostingUrlMissingError` — Represents the error returned when the hosting.type field is set to external but the required hosting.url field is absent from the request.
              - `code` (string) **REQ** [enum=['DEPENDENT_FIELD_MISSING']] — Represents the error code identifying the type of validation failure.
Possible values:
DEPENDENT_FIELD_MISSING - The required hosting.url field is absent when hosting.type is set to external.
              - `details` (object) **REQ** — Represents the validation details associated with the error, including the API name and JSON path of the missing dependent field and the field it depends on.
                - `dependee` (object) **REQ** — Represents the field on which the missing field depends, including its API name and JSON path within the request payload.
                  - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the controlling field whose value made the missing field required.
                  - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path of the controlling field within the request payload.
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field that is missing from the request.
                - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path of the missing field within the request payload.
              - `message` (string) **REQ** [enum=['Dependent Field missing']] — Represents the error message describing the validation failure.
Possible values:
Dependent Field missing - The required hosting.url field is absent because the hosting.type field is set to external.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response.
Possible values:
error - Indicates that the request failed due to a missing dependent field.
            - `WidgetLimitExceededError` — Represents the error response returned when the maximum allowed number of widgets has been reached in the CRM organization.
              - `code` (string) **REQ** [enum=['LIMIT_EXCEEDED']] — Represents the error code indicating the nature of the failure.
Possible values:
LIMIT_EXCEEDED - The maximum allowed number of widgets has been reached.
              - `details` (object) **REQ** — Represents additional details about the widget limit violation, including the API name, JSON path, and the maximum allowed widget limit.
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the widget for which the limit was exceeded.
                - `limit` (integer/int32) **REQ** — Represents the maximum number of widgets allowed in the CRM organization.
                - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path to the field or element in the request payload that triggered the widget limit error.
              - `message` (string) **REQ** [enum=['sorry, you have reached the widget limit of 50']] — Represents the error message describing the widget limit violation.
Possible values:
sorry, you have reached the widget limit of 50 - The maximum number of 50 widgets allowed in the CRM organization has been reached.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response.
Possible values:
error - Indicates that the request failed because the widget limit has been exceeded.
            - `MobileCompatibilityMismatchError` — Represents the error response returned when the mobile_compatible value is not valid for the selected widget type.
              - `code` (string) **REQ** [enum=['DEPENDENT_MISMATCH']] — Represents the error code identifying the type of dependency mismatch.
Possible values:
DEPENDENT_MISMATCH - The mobile_compatible value is not valid for the selected widget type.
              - `details` (object) **REQ** — Represents the validation details identifying the field for which the mobile compatibility value is incompatible with the selected widget type.
                - `dependee` (object) **REQ** — Represents the dependent field whose value conflicts with the mobile compatibility setting of the selected widget type.
                  - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the dependent field that conflicts with the mobile compatibility setting.
                  - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path to the dependent field that conflicts with the mobile compatibility setting.
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field for which the mobile compatibility mismatch error occurred.
                - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path to the field for which the mobile compatibility mismatch error occurred.
              - `message` (string) **REQ** [enum=['dependent field is not matching']] — Represents the error message describing the mobile compatibility mismatch.
Possible values:
dependent field is not matching - The value provided for the dependent field is not compatible with the selected widget type.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response for this error.
Possible values:
error - Indicates that the request failed due to a mobile compatibility mismatch.
            - `WidgetProcessingServiceError` — Represents the error response returned when an internal dependent service fails while processing a widget request in Zoho CRM.
              - `code` (string) **REQ** [enum=['CANNOT_PROCESS']] — Represents the error code identifying the type of processing failure.
Possible values:
CANNOT_PROCESS - The widget request could not be processed due to an internal dependent service failure.
              - `details` (object) **REQ** — Represents an object containing additional details about the internal service failure.
              - `message` (string) **REQ** [enum=['internal error']] — Represents the error message describing the internal service failure.
Possible values:
internal error - Indicates that an internal dependent service failed while processing the widget request.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the response when an internal dependent service failure occurs.
Possible values:
error - Indicates that the request failed due to an internal service processing error.
            - `HostingIndexMissingError` — Represents an error response returned when the hosting.type field is set to zoho but the required hosting.index field is absent from the request payload.
              - `code` (string) **REQ** [enum=['DEPENDENT_FIELD_MISSING']] — Represents the error code identifying the type of validation failure.
Possible values:
DEPENDENT_FIELD_MISSING - The required hosting.index field is missing when hosting.type is set to zoho.
              - `details` (object) **REQ** — Represents the validation details associated with the error, identifying the missing field and its location in the request payload.
                - `dependee` (object) **REQ** — Represents the dependent field details that require the missing field to be present in the request.
                  - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the dependent field that requires the missing hosting.index field.
                  - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path of the dependent field within the request payload that requires the missing hosting.index field.
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field in the request that triggered the validation error.
                - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path of the field in the request that triggered the validation error.
              - `message` (string) **REQ** [enum=['dependent field index is missing']] — Represents the error message describing the validation failure.
Possible values:
dependent field index is missing - The required hosting.index field was not provided in the request when hosting.type is set to zoho.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response for this error.
Possible values:
error - Indicates the request failed due to a missing dependent field.
            - `WidgetFeatureNotEnabledError` — Represents the error response returned when attempting to create or update a widget with a type whose feature is not yet enabled in the organization.
              - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code returned when a widget feature is not enabled in the organization.
Possible values:
INVALID_DATA - The request references a widget type whose feature is not yet enabled in the organization.
              - `details` (object) **REQ** — Represents an object containing additional details about the validation error, including the API name and JSON path of the field that caused the error.
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the widget field that triggered the feature-not-enabled error.
                - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path to the field in the request payload that triggered the feature-not-enabled error.
              - `message` (string) **REQ** [enum=['feature is not enabled yet for the type']] — Represents the error message describing why the request failed.
Possible values:
feature is not enabled yet for the type - The widget type specified in the request references a feature that is not yet enabled in the organization.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response.
Possible values:
error - Indicates that the request failed because the widget feature is not enabled in the organization.
            - `ApiNameUpdateNotAllowedError` — Represents the error response returned when an attempt is made to update the api_name field of an existing widget, which is not permitted.
              - `code` (string) **REQ** [enum=['NOT_ALLOWED']] — Represents the error code indicating that the requested operation is not allowed.
Possible values:
NOT_ALLOWED - The api_name field of an existing widget cannot be updated.
              - `details` (object) **REQ** — Represents the details of the error, including the API name and JSON path of the field that caused the violation.
                - `api_name` (string) [maxLen=255] — Represents the API name of the widget field that caused the error.
                - `json_path` (string) [maxLen=255] — Represents the JSON path to the api_name field in the request body that triggered the error.
              - `message` (string) **REQ** [enum=['api_name update is not allowed']] — Represents the error message describing why the request was rejected.
Possible values:
api_name update is not allowed - The api_name field of a widget cannot be modified after it has been created.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the response.
Possible values:
error - The request failed because the api_name field of an existing widget cannot be updated.
      - `InvalidMetadataBodyError` — Represents an error response returned when the metadata parameter contains an invalid body, such as an empty string or a JSON object instead of the expected JSON array format.
        - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code indicating the nature of the failure.
Possible values:
INVALID_DATA - The metadata parameter contains an invalid body.
        - `details` (object) **REQ** — Represents the additional details about the error, including the expected data type for the metadata parameter.
          - `expected_data_type` (string) **REQ** [enum=['json']] — Represents the expected data type for the metadata parameter.
Possible values:
json - The metadata parameter must be a valid JSON array.
        - `message` (string) **REQ** [enum=['invalid body']] — Represents the error message describing the invalid metadata body condition.
Possible values:
invalid body - The metadata parameter contains an invalid body.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response.
Possible values:
error - The request failed due to an invalid metadata body.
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
      - `WidgetsFieldTypeError` — Represents an error response returned when the widgets field in the request body contains a value of an invalid data type, including validation details such as the API name, JSON path, and maximum length of the invalid field.
        - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code indicating the type of validation failure.
Possible values:
INVALID_DATA - The widgets field in the request body has an invalid data type.
        - `details` (object) **REQ** — Represents the validation details associated with the field type error, including the API name, JSON path, and maximum length of the invalid field.
          - `maximum_length` (integer/int32) **REQ** — Represents the maximum length allowed for the field that failed validation.
          - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the widget field that failed validation.
          - `json_path` (string) **REQ** [maxLen=1000] — Represents the JSON path to the field in the request body that failed validation.
        - `message` (string) **REQ** [enum=['invalid data']] — Represents the error message describing the validation failure.
Possible values:
invalid data - The widgets field in the request body contains a value of an invalid data type.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response.
Possible values:
error - Indicates that the request failed due to a field type validation error.
      - `ExpectedParamMissingError` — Represents the error response returned when a required parameter is not included in the multipart form-data request body.
        - `code` (string) **REQ** [enum=['EXPECTED_PARAM_MISSING']] — Represents the error code indicating that a required parameter is missing from the request.
Possible values:
EXPECTED_PARAM_MISSING - A required parameter was not included in the multipart form-data request body.
        - `details` (object) **REQ** — Represents the error details listing the names of the required parameters that are missing from the request.
          - `params` (array of string) [maxItems=2] **REQ** — Represents the list of expected parameter names that are missing from the request.
            items: [maxLen=30]
        - `message` (string) **REQ** [enum=['One of the expected parameter is missing']] — Represents the error message describing the missing parameter condition.
Possible values:
One of the expected parameter is missing - Indicates that at least one required parameter was not included in the request.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the API response for this error.
Possible values:
error - Indicates that the request failed due to a missing required parameter.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **403**: No permission to perform an action on this record. Resolution: The CRM administrator must grant the required widget settings permission to the user's profile. — Schema: `NoPermissionError` [application/json]
    > Represents the error response returned when the user's profile does not have the required permission to perform the requested action on widget settings.
    schema: `NoPermissionError`
    - `code` (string) **REQ** [enum=['NO_PERMISSION']] — Represents the error code indicating a permission denial.
Possible values:
NO_PERMISSION - The user's profile does not have the required permission to perform the action on widget settings.
    - `details` (object) **REQ** — Represents an object containing details about the missing permissions that caused the error.
      - `permissions` (array of string) [maxItems=5] **REQ** — Represents the list of permission names that the user's profile is missing for the requested action.
        items: [maxLen=255]
    - `message` (string) **REQ** [enum=['no permission to perform an action on this record']] — Represents the error message describing the permission denial.
Possible values:
no permission to perform an action on this record - The user does not have the required profile permission to perform the action on the requested widget resource.
    - `status` (string) **REQ** [enum=['error']] — Represents the status of the response.
Possible values:
error - Indicates that the request failed due to a permission denial.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

**Scopes:** ZohoCRM.settings.widgets.UPDATE
