# POST /settings/wizards
**Operation:** `createWizard` — Create a Wizard
> To create a wizard configuration for a specified module in your Zoho CRM organization.

**Request Body** (required) — application/json
> The request body must contain a wizards array with one object.
  > The request body must contain a wizards array with one object. The object defines the wizard configuration, including the module, name, active status, profiles or portal user types, and containers.
  - `wizards` (array of object) [maxItems=1] **REQ** — Specify the wizard configuration to create. The array must contain one wizard object with the module, name, active status, and containers.
    - `module` (object) **REQ** — Specify the module for which the wizard is configured. Either the api_name or the id of the module must be provided.
    - `name` (string) **REQ** [maxLen=30] — Specify the name of the wizard.
    - `profiles` (array) [maxItems=50] — Specify the list of profiles that are allowed to access this wizard. Either the profiles or the portal_user_types field must be provided.
    - `portal_user_types` (array) [maxItems=50] — Specify the list of client portal user types allowed to access this wizard. Either the profiles or the portal_user_types field must be provided.
    - `active` (boolean) **REQ** — Specify whether the wizard is currently enabled.
Possible values:
true - The wizard is active and accessible to users.
false - The wizard is inactive and not accessible to users.
    - `containers` (array) **REQ** [maxItems=7] — Specify the containers that define the layout and screen flow of the wizard. Each container is associated with a layout and includes screens, segments, and chart data.
    anyOf:
        additionalProperties: any
        additionalProperties: any

**Responses:**

- **201**: Returns the status and details of the newly created wizard, including the unique ID assigned to the wizard. [application/json]
    > Represents the response body returned after a successful wizard creation, containing the status, code, message, and details of the newly created wizard.
    - `wizards` (array of object) [maxItems=1] **REQ** — Represents the list of wizards created in the request.
      - `status` (string) **REQ** [enum=['success']] — Indicates whether the wizard creation was successful.
Possible values:
success - The wizard was created successfully.
      - `code` (string) **REQ** [enum=['SUCCESS']] — Represents the status code of the wizard creation request.
Possible values:
SUCCESS - The wizard was created successfully.
      - `message` (string) **REQ** [maxLen=255] — Represents the message returned from the server after successful wizard creation.
      - `details` (object) **REQ** — Represents additional details about the created wizard, including the unique ID assigned to the wizard.
        - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique ID of the newly created wizard.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **400**: The wizard definition is invalid or fails one or more validation checks. Resolution: The request must include all required fields with valid values, and any dependent fields must be present in the payload. [application/json]
    > Represents the error response body returned when wizard creation fails due to one or more validation errors.
    oneOf:
        - `wizards` (array of object) [maxItems=1] **REQ** — Represents the list of validation results for each wizard in the request body.
          oneOf:
              - `status` (string) **REQ** [enum=['error']] — Indicates the outcome of the wizard creation request for this item.
Possible values:
error - The wizard creation request failed due to a validation error.
              - `code` (string) **REQ** [enum=['DEPENDENT_FIELD_MISSING']] — Represents the error code for the validation failure.
Possible values:
DEPENDENT_FIELD_MISSING - Indicates that a required dependent field is missing from the wizard creation request.
              - `message` (string) **REQ** [maxLen=255] — Represents the error message describing the validation failure for the wizard creation request.
              - `details` (object) **REQ** — Represents additional details about the field that failed validation, including the API name, JSON path, expected data type, and dependent field information.
                - `api_name` (string) [maxLen=255] — Represents the API name of the field involved in the validation error.
                - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path that identifies the invalid field within the request payload.
                - `expected_data_type` (string) [maxLen=100] — Represents the expected data type for the field, returned when the validation error is caused by a type mismatch.
                - `regex` (string) [maxLen=500] — Represents the validation pattern that the field value must satisfy.
                - `merge_field` (string) [maxLen=255] — Represents the merge field value that caused the validation error.
                - `maximum_length` (integer/int32) — Represents the maximum allowed length for the field, returned when the provided value exceeds the limit.
                - `id` (string/int64) [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the field involved in the validation error.
                - `dependee` (object) — Represents the details of the field that the failing field depends on, returned when the error code is DEPENDENT_FIELD_MISSING.
                  - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field that the failing field depends on.
                  - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path of the field that the failing field depends on, within the request payload.
              - `status` (string) **REQ** [enum=['error']] — Indicates that the request failed.
Possible values:
error - The request encountered an error.
              - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code identifying the type of validation failure.
Possible values:
INVALID_DATA - The request contains a field value that does not meet the validation requirements.
              - `message` (string) **REQ** [maxLen=255] — Represents the description of the validation error.
              - `details` (object) **REQ** — Represents additional details about the field or value that failed validation, including the field's API name, JSON path, and other diagnostic information.
                - `api_name` (string) [maxLen=255] — Represents the API name of the field involved in the validation error, if applicable.
                - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path pointing to the invalid field in the request payload.
                - `expected_data_type` (string) [maxLen=100] — Represents the expected data type for the field, returned when the error is related to a data type mismatch.
                - `regex` (string) [maxLen=500] — Represents the validation pattern that the field value must satisfy, if applicable.
                - `merge_field` (string) [maxLen=255] — Represents the merge field value that caused the validation error, if applicable.
                - `maximum_length` (integer/int32) — Represents the maximum allowed length for the field when the provided value exceeds the permitted length.
                - `id` (string/int64) [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the field involved in the validation error.
                - `dependee` (object) — Represents the details of the field that another field depends on, returned when the error code is DEPENDENT_FIELD_MISSING.
                  - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field on which the current field depends.
                  - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path of the depended-on field in the request payload.
              - `status` (string) **REQ** [enum=['error']] — Indicates the status of the wizard creation request for this record.
Possible values:
error - Indicates that the request failed.
              - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code returned when the request contains invalid data.
Possible values:
INVALID_DATA - The request contains invalid data.
              - `message` (string) **REQ** [maxLen=255] — Represents the description of the validation error.
              - `details` (object) **REQ** — Represents additional details about the validation error, including the list of accepted values for the field.
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field that received an invalid value.
                - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path pointing to the invalid field in the request payload.
                - `supported_values` (array of string) [maxItems=50] **REQ** — Represents the list of accepted values for the field that received an invalid value.
                  items: [maxLen=255]
              - `status` (string) **REQ** [enum=['error']] — Indicates that the request failed.
Possible values:
error - The request was not processed successfully due to a validation error.
              - `code` (string) **REQ** [enum=['MANDATORY_NOT_FOUND']] — Represents the error code returned when a mandatory field is missing from the request.
Possible values:
MANDATORY_NOT_FOUND - Indicates that a required field was not found in the request payload.
              - `message` (string) **REQ** [maxLen=255] — Represents the description of the validation error.
              - `details` (object) **REQ** — Represents additional details about the field or value that failed validation.
                - `api_name` (string) [maxLen=255] — Represents the API name of the field involved in the validation error, if applicable.
                - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path pointing to the field in the request payload that triggered the validation error.
                - `expected_data_type` (string) [maxLen=100] — Represents the expected data type for the field when the validation error is related to a type mismatch.
                - `regex` (string) [maxLen=500] — Represents the validation pattern that the field value must satisfy, if applicable.
                - `merge_field` (string) [maxLen=255] — Represents the merge field value that caused the validation error, if applicable.
                - `maximum_length` (integer/int32) — Represents the maximum allowed character length for the field when the provided value exceeds the limit.
                - `id` (string/int64) [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the field involved in the validation error.
                - `dependee` (object) — Represents the details of the field on which another field depends, included when the error code is DEPENDENT_FIELD_MISSING.
                  - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field on which the validated field depends.
                  - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path of the depended-on field in the request payload.
              - `status` (string) **REQ** [enum=['error']] — Indicates the result of the request for this record.
Possible values:
error - The request failed due to a duplicate data validation error.
              - `code` (string) **REQ** [enum=['DUPLICATE_DATA']] — Represents the error code for the duplicate data validation failure.
Possible values:
DUPLICATE_DATA - The request contains a duplicate value for a field that requires unique data.
              - `message` (string) **REQ** [maxLen=255] — Represents the error message describing the duplicate data validation failure.
              - `details` (object) **REQ** — Represents additional details about the field or value that failed validation.
                - `api_name` (string) [maxLen=255] — Represents the API name of the field involved in the duplicate data validation error, if applicable.
                - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path pointing to the field in the request payload that triggered the duplicate data validation error.
                - `expected_data_type` (string) [maxLen=100] — Represents the expected data type for the field that triggered the error, present when the error is caused by a data type mismatch.
                - `regex` (string) [maxLen=500] — Represents the validation pattern that the field value must satisfy.
                - `merge_field` (string) [maxLen=255] — Represents the merge field value that caused the validation error.
                - `maximum_length` (integer/int32) — Represents the maximum allowed length for the field.
                - `id` (string/int64) [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique numeric identifier of the field that failed validation.
                - `dependee` (object) — Represents the details of the field that another field depends on, present in DEPENDENT_FIELD_MISSING errors.
                  - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field on which the failing field depends.
                  - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path of the field on which the failing field depends, as it appears in the request payload.
              - `status` (string) **REQ** [enum=['error']] — Represents the status of the response for this record.
Possible values:
error - Indicates that the request failed.
              - `code` (string) **REQ** [enum=['DEPENDENT_MISMATCH']] — Represents the error code for the validation failure.
Possible values:
DEPENDENT_MISMATCH - The field value does not match the expected value of the field it depends on.
              - `message` (string) **REQ** [maxLen=255] — Represents the error message describing the dependency mismatch validation failure.
              - `details` (object) **REQ** — Represents additional details about the field that has a dependency mismatch.
                - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field that caused the dependency mismatch.
                - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path pointing to the invalid field in the request payload.
                - `dependee` (object) **REQ** — Represents the details of the field whose value caused the dependency mismatch condition.
                  - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the dependee field whose value triggered the mismatch condition.
                  - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path of the dependee field in the request payload.
        - `status` (string) **REQ** [enum=['error']] — Indicates that the request failed.
Possible values:
error - The request was not processed due to a validation failure.
        - `code` (string) **REQ** [enum=['MANDATORY_NOT_FOUND']] — Represents the error code returned when a mandatory field is missing from the request.
Possible values:
MANDATORY_NOT_FOUND - Indicates that a required field was not found in the request.
        - `message` (string) **REQ** [maxLen=255] — Represents the description of the validation error.
        - `details` (object) **REQ** — Represents additional details about the mandatory field validation error, including the API name, JSON path, and other contextual information about the field that caused the error.
          - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field involved in the error, if applicable.
          - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path pointing to the invalid field in the request payload.
          - `expected_data_type` (string) [maxLen=100] — Represents the expected data type for the field, when the error is related to a type mismatch.
          - `regex` (string) [maxLen=500] — Represents the validation pattern that the field value must satisfy, if applicable.
          - `merge_field` (string) [maxLen=255] — Represents the merge field value that caused the validation error, if applicable.
          - `maximum_length` (integer/int32) — Represents the maximum allowed length for the field when the submitted value exceeds the permitted length.
          - `id` (string/int64) [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the resource that caused the error, such as a layout, field, or profile ID.
          - `dependee` (object) — Represents the details of the field on which the missing mandatory field depends.
            - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field on which the missing mandatory field depends.
            - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path of the dependee field in the request payload.
        - `status` (string) **REQ** [enum=['error']] — Indicates that the request failed.
Possible values:
error - The request was not processed successfully.
        - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code returned when invalid data is submitted in the request.
Possible values:
INVALID_DATA - The request contains invalid data.
        - `message` (string) **REQ** [maxLen=255] — Represents the description of the validation error.
        - `details` (object) **REQ** — Represents additional details about the validation error, including the field name, JSON path, and other context relevant to the INVALID_DATA error.
          - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field involved in the validation error, if applicable.
          - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path pointing to the invalid field in the request payload.
          - `expected_data_type` (string) [maxLen=100] — Represents the expected data type for the field involved in a type mismatch error.
          - `regex` (string) [maxLen=500] — Represents the validation pattern that the field value must satisfy, when applicable.
          - `merge_field` (string) [maxLen=255] — Represents the merge field value that caused the validation error, when applicable.
          - `maximum_length` (integer/int32) — Represents the maximum allowed length for the field when the provided value exceeds the limit.
          - `id` (string/int64) [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the identifier that caused the error, such as a layout, field, or profile ID.
          - `dependee` (object) — Represents details of the field on which another field depends.
            - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field on which another field depends.
            - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path of the depended-on field in the request payload.
        - `status` (string) **REQ** [enum=['error']] — Indicates the status of the request.
Possible values:
error - Indicates that the request failed.
        - `code` (string) **REQ** [enum=['DEPENDENT_FIELD_MISSING']] — Represents the error code returned when a required dependent field is missing from the request.
Possible values:
DEPENDENT_FIELD_MISSING - A field that another field depends on was not included in the request.
        - `message` (string) **REQ** [maxLen=255] — Represents the error message describing the validation failure.
        - `details` (object) **REQ** — Represents additional details about the DEPENDENT_FIELD_MISSING validation error, including the API name, JSON path, and information about the field that is missing its dependency.
          - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field involved in the DEPENDENT_FIELD_MISSING error, if applicable.
          - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path pointing to the invalid field in the request payload.
          - `expected_data_type` (string) [maxLen=100] — Represents the expected data type for the field when the error is related to a type mismatch.
          - `regex` (string) [maxLen=500] — Represents the validation pattern that the submitted value must satisfy, when the error is related to a pattern constraint.
          - `merge_field` (string) [maxLen=255] — Represents the merge field value that caused the validation error, if applicable.
          - `maximum_length` (integer/int32) — Represents the maximum allowed length for the field when the provided value exceeds the limit.
          - `id` (string/int64) [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the identifier that caused the error, such as a layout, field, or profile ID.
          - `dependee` (object) — Represents the details of the field that another field depends on, returned when the error code is DEPENDENT_FIELD_MISSING.
            - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field on which the missing dependent field depends.
            - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path of the depended-on field in the request payload.
        - `status` (string) **REQ** [enum=['error']] — Indicates that the request failed.
Possible values:
error - The request was not processed successfully.
        - `code` (string) **REQ** [enum=['DUPLICATE_DATA']] — Represents the error code for the response.
Possible values:
DUPLICATE_DATA - Error code indicating that the request contains duplicate data.
        - `message` (string) **REQ** [maxLen=255] — Represents the error message describing the validation error.
        - `details` (object) **REQ** — Represents additional details about the DUPLICATE_DATA error, including the API name and JSON path of the field involved.
          - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field involved in the DUPLICATE_DATA error.
          - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path to the invalid field in the request payload that caused the duplicate data error.
          - `expected_data_type` (string) [maxLen=100] — Represents the expected data type for the field, returned when the error is caused by a data type mismatch.
          - `regex` (string) [maxLen=500] — Represents the validation pattern that the submitted value must satisfy, when applicable.
          - `merge_field` (string) [maxLen=255] — Represents the merge field value that caused the validation error, when applicable.
          - `maximum_length` (integer/int32) — Represents the maximum allowed length for the field when the submitted value exceeds the permitted limit.
          - `id` (string/int64) [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the identifier of the resource, such as a layout, field, or profile ID, that caused the duplicate data error.
          - `dependee` (object) — Represents the details of the field that the affected field depends on.
            - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field that the affected field depends on.
            - `json_path` (string) **REQ** [maxLen=255] — Represents the JSON path of the field that the affected field depends on, as it appears in the request payload.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **401**: The access token does not include the required scope or is invalid. Resolution: A new access token must be generated with the required scope for this API. [application/json]
    > Represents the error response returned when authentication credentials are missing or invalid.
    oneOf:
        - `code` (string) **REQ** [enum=['OAUTH_SCOPE_MISMATCH']] — Represents the error code returned when the OAuth access token does not include the required scope for this API.
Possible values:
OAUTH_SCOPE_MISMATCH - The access token does not include the required scope to access this URL.
        - `details` (object) **REQ** — Represents an empty object returned with no additional error context for this error type.
        - `message` (string) **REQ** [maxLen=255] — Represents the error message describing the authentication failure.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the response.
Possible values:
error - Indicates that the request failed due to an authentication error.
        - `code` (string) **REQ** [enum=['INVALID_TOKEN']] — Represents the error code returned when the OAuth access token is invalid or has expired.
Possible values:
INVALID_TOKEN - The access token provided is invalid or has expired.
        - `details` (object) **REQ** — Represents an empty object returned with no additional error context for this error type.
        - `message` (string) **REQ** [maxLen=255] — Represents the error message describing the authentication failure.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the response.
Possible values:
error - Indicates that the request failed due to an authentication error.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **403**: Permission denied to create wizards in Zoho CRM. Resolution: The CRM administrator must grant the required settings permission to the user's profile. [application/json]
    > Represents the error returned when the user's CRM profile does not have permission to perform the operation.
    - `code` (string) **REQ** [enum=['NO_PERMISSION']] — Represents the error code indicating that the user's CRM profile does not have permission to perform this operation.
Possible values:
NO_PERMISSION - The user's CRM profile does not have permission to create wizards.
    - `details` (object) **REQ** — Represents additional details about the permissions required to perform this operation.
      - `permissions` (array of string) [maxItems=50] **REQ** — Represents the list of CRM permissions required to perform the requested operation.
        items: [maxLen=255]
    - `message` (string) **REQ** [maxLen=255] — Represents the error message describing why the request was denied.
    - `status` (string) **REQ** [enum=['error']] — Represents the status of the response.
Possible values:
error - Indicates that the request failed due to insufficient permissions.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **404**: The requested URL does not match a valid endpoint. Resolution: The request URL must be verified to ensure it matches a valid endpoint pattern. [application/json]
    > Represents the error response returned when the requested URL does not match a valid endpoint.
    oneOf:
        - `status` (string) **REQ** [enum=['error']] — Indicates that the request failed.
Possible values:
error - The request resulted in an error.
        - `code` (string) **REQ** [enum=['INVALID_URL_PATTERN']] — Represents the error code indicating that the requested URL does not match a valid endpoint.
Possible values:
INVALID_URL_PATTERN - The requested URL does not match any valid endpoint pattern.
        - `message` (string) **REQ** [maxLen=255] — Represents the error message explaining why the request URL was rejected.
        - `details` (object) **REQ** — Represents additional contextual information about the error, if any.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

**Scopes:** ZohoCRM.settings.wizards.CREATE
