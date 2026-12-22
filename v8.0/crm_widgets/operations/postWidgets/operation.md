# POST /settings/widgets
**Operation:** `postWidgets` — Create a Widget
> To create a new widget configuration in your Zoho CRM organization. The widget can be registered under a specific source, hosting mode, and widget type.

**Request Body** — multipart/form-data
> The request body must contain a multipart/form-data payload with the widget ZIP file and its metadata. The payload includes the binary file content in the `code` field and a `metadata` object containing the widget configuration.
  > Represents the multipart form data required to upload a widget ZIP file, including the binary file content and the widget metadata.
  - `code` (string/binary) — Specify the binary content of the widget ZIP file to be uploaded.
  - `metadata` (object `WidgetBatchPayload`) — Specify the JSON string containing the metadata of the widget package being uploaded. This should include details such as widget name, type, hosting information, and other relevant configuration parameters.
    schema: `WidgetBatchPayload`
    - `widgets` (array of object `WidgetConfigPayload`) [maxItems=1] **REQ** — Specify the widget configuration objects to include in the request. Refer to the [Widget Configuration Payload](crm_widgets.yaml#$.components.schemas.WidgetConfigPayload) resource for valid values.
      schema: `WidgetConfigPayload`
      - `api_name` (string) [maxLen=50, pattern=^(?!.*__)(?!_)(?!.*_$)[a-zA-Z][a-zA-Z0-9_]*$, nullable] — Represents the unique API identifier for the widget, used to reference it programmatically across the CRM.
      - `hosting` (object `WidgetHostingMutableAlt`) **REQ** — Contains configuration related to widget hosting. (Required)
        schema: `WidgetHostingMutableAlt`
      - `name` (string) **REQ** [maxLen=30, pattern=^([^!-,:-@\[-^`{-~]+)$] — Represents the display name of the widget.
      - `description` (string) [maxLen=250, nullable] — Represents a short description explaining the purpose of the widget.
      - `mobile_compatible` (boolean) [nullable] — Indicates whether the widget supports mobile devices.
Possible values:
true - The widget is compatible with mobile devices.
false - The widget is not compatible with mobile devices.
      - `type` (string) **REQ** [enum=[10 values]] — Represents the type and placement of the widget within the CRM interface.
Possible values:
related_list - The widget is embedded in the related list section of a record detail page.
webtab - The widget is displayed as a web tab in the CRM navigation.
sales_signals - The widget is placed in the Sales Signals panel.
home_page_dashboard - The widget appears on the CRM home page dashboard.
custom_button - The widget is triggered via a custom button.
setup_page - The widget is embedded within a CRM setup page.
wizard - The widget is integrated into a CRM Wizard flow.
blueprint - The widget is used within a Blueprint stage.
record_list - The widget is embedded in a module record list view.
record_detail - The widget is embedded in a record detail view.

**Responses:**

- **201**: Returns a 201 Created response containing the result for each submitted widget, including the widget ID, API name, status code, and message. — Schema: `WidgetSubmissionResponse` [application/json]
    > Represents the response returned after submitting a widget creation request, containing the result for each submitted widget in the widgets array.
    schema: `WidgetSubmissionResponse`
    - `widgets` (array of object `WidgetOperationResult`) [maxItems=1] — Represents the list of per-item operation results. Each element in the array corresponds to the outcome of a submitted widget operation, including a status code, message, and details referencing the affected widget.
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

- **400**: The widget creation request failed validation. Resolution: The request body must include all required fields with valid values, including a supported widget type and the required metadata parameters. [application/json]
    > Represents the 400 Bad Request response body returned when the widget creation request fails validation. Contains one of the supported error response structures, either a wrapper object with a widgets array holding per-widget validation errors, or a root-level error object describing a request-wide failure such as an invalid metadata body, incorrect widgets field type, missing required parameter, unavailable feature, or missing expected parameter.
    oneOf:
        - `widgets` (array of object) [maxItems=25] **REQ** — Represents the array of error objects returned for each widget in the request that failed validation.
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
      - `RequiredParameterMissingError` — Represents the error response returned when a required parameter is not provided in the request. Includes the error code, status, message, and details about the missing parameter.
        - `code` (string) **REQ** [enum=['REQUIRED_PARAM_MISSING']] — Represents the error code indicating that a required parameter is missing.
Possible values:
REQUIRED_PARAM_MISSING - The request is missing a required parameter.
        - `details` (object) **REQ** — Represents an object containing additional details about the missing parameter, including the name of the parameter that was not provided.
          - `param_name` (string) **REQ** [maxLen=255] — Represents the name of the required parameter that was not provided in the request.
        - `message` (string) **REQ** [enum=[2 values]] — Represents the error message describing the missing parameter condition.
Possible values:
One of the expected param is missing - Indicates that a required parameter was not included in the request.
One of the expected parameter is missing - Indicates that a required parameter was not included in the request.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the response, indicating that the request resulted in an error.
Possible values:
error - The request failed due to a missing required parameter.
      - `FeatureNotAvailableError` — Represents the error response returned when an attempt is made to use the widgets feature in a Zoho CRM edition that does not support it.
        - `code` (string) **REQ** [enum=['FEATURE_NOT_AVAILABLE']] — Represents the error code indicating the feature is not available in the current edition.
Possible values:
FEATURE_NOT_AVAILABLE - The requested feature is not supported in the current Zoho CRM edition.
        - `details` (object) **REQ** — Represents the additional details associated with the error. This object is empty for this error type.
        - `message` (string) **REQ** [enum=["your edition doesn't support this feature"]] — Represents the error message describing the reason the feature is unavailable.
Possible values:
your edition doesn't support this feature - Indicates that the current Zoho CRM edition does not include the widgets feature.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the response.
Possible values:
error - Indicates the request failed because the feature is not available in the current edition.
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

- **403**: Permission denied to access widget settings. Resolution: The CRM administrator must grant the required profile permission to perform actions on widget settings. — Schema: `NoPermissionError` [application/json]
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

**Scopes:** ZohoCRM.settings.widgets.CREATE
