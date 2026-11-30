# PATCH /settings/wizards/{id}
**Operation:** `updateWizard` — Update a Wizard
> To update the configuration of a specified wizard in your Zoho CRM organization, including its screens, containers, field configurations, and conditional rules.

**Parameters:**
- `id` (path, string/int64, required) [maxLen=19, minLen=1, pattern=^[0-9]+$]: Specify the unique ID of the wizard to retrieve or delete.

**Request Body** (required) — application/json
> The request body must contain a wizards array with one object.
  > Specify the wizard configuration to update, including its module, name, active status, profiles, portal user types, and containers.
  - `wizards` (array of object) [maxItems=1] **REQ** — Specify the list of wizard definitions to update. Only one wizard can be updated per request.
    - `module` (object) — Specify the module for which the wizard is configured. Provide either the `api_name` or the `id` of the module.
      - `api_name` (string) [maxLen=50] — Specify the API name of the module. Refer to the [Retrieve modules](modules.yaml#$.paths./settings/modules.get) resource for valid values.
      - `id` (string/int64) [maxLen=19, minLen=1, pattern=^[0-9]+$] — Specify the unique identifier of the module. Refer to the [Retrieve modules](modules.yaml#$.paths./settings/modules.get) resource for valid values.
      anyOf:
          additionalProperties: any
          additionalProperties: any
    - `name` (string) [maxLen=30] — Specify the unique name of the wizard.
    - `portal_user_types` (array of object) [maxItems=500] — Specify the client portal user types that are allowed to access the wizard.
      - `name` (string) [maxLen=255] — Specify the internal name of the portal user type.
      - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Specify the unique ID of the portal user type to grant access to the wizard.
      - `_delete` (boolean) — Specify `true` to remove this existing portal user type from the wizard.
    - `profiles` (array of object) [maxItems=500] — Specify the list of Profiles that are allowed to access the wizard.
      - `name` (string) [maxLen=255] — Specify the API name of the profile.
      - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]{1,19}$] — Specify the unique ID of the profile. Refer to the [Profiles](profiles.yaml#$.paths./settings/profiles.get) resource for valid values.
      - `_delete` (boolean) — Specify `true` to remove this existing profile from the wizard.
    - `active` (boolean) — Specify whether the wizard is active.
Possible values:
true - The wizard is active and accessible to users.
false - The wizard is inactive and not accessible to users.
    - `containers` (array of object) [maxItems=7] — Specify the containers that associate a layout with its wizard screens and chart definition.
      - `_delete` (boolean) — Specify `true` to delete this existing container.
      - `layout` (object) **REQ** — Specify the layout from which the wizard fields are sourced.
        - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]{1,19}$] — Specify the unique numeric identifier of the layout. Refer to the [Get layouts metadata](layouts.yaml#$.paths./settings/layouts.get) resource for valid values.
        - `name` (string) [maxLen=50] — Specify the name of the layout. This value is used for readability only and is not used for layout resolution.
        - `_delete` (boolean) — Specify `true` to remove this layout binding from the container.
      - `chart_data` (object) — Specify the chart data that represents the visual flow between screens in the wizard, including nodes, connections, and the color palette.
        - `nodes` (array of object) [maxItems=75] **REQ** — Specify the visual nodes representing screens in the wizard flow.
          - `pos_x` (integer/int32) **REQ** — Specify the X-coordinate, in pixels, of the node on the wizard canvas.
          - `pos_y` (integer/int32) **REQ** — Specify the Y-coordinate, in pixels, of the node on the wizard canvas.
          - `start_node` (boolean) **REQ** — Specify whether this node is the starting screen in the wizard flow.
Possible values:
true - This node is the starting screen of the wizard flow.
false - This node is not the starting screen of the wizard flow.
          - `screen` (object) **REQ** — Specify the screen represented by this node. Use either the ID of an existing screen or a temporary reference ID for a screen created in the same request.
            - `id` (string/int64) [maxLen=19, minLen=1, pattern=^[0-9]+$] — Specify the unique ID of the screen represented by this node. Refer to the [Get wizard details](wizards.yaml#$.paths./settings/wizards/{id}.get) resource for valid values.
            - `reference_id` (string) [maxLen=50, pattern=\{\{[a-zA-Z0-9]+\}\}] — Specify the temporary identifier used to reference a screen that is created or updated in the same request.
            - `display_label` (string) [maxLen=255] — Specify the display label of the screen as it appears in the wizard UI.
            oneOf:
                additionalProperties: any
                additionalProperties: any
        - `connections` (array of object) [maxItems=75] — Specify the connections between source buttons and target screens in the wizard flow.
          - `source_button` (object) **REQ** — Specify the button from which the connection originates.
            - `id` (string/int64) [maxLen=19, minLen=1, pattern=^[0-9]+$] — Specify the unique ID of the source button. Refer to the [Get wizard details](wizards.yaml#$.paths./settings/wizards/{id}.get) resource for valid values.
            - `reference_id` (string) [maxLen=50, pattern=\{\{[a-zA-Z0-9]+\}\}] — Temporary identifier used to reference a button created in the same payload.
            - `display_label` (string) [maxLen=255] — Specify the display label of the source button.
            oneOf:
                additionalProperties: any
                additionalProperties: any
          - `target_screen` (object) **REQ** — Specify the target screen node in the wizard flow that this connection points to. Either an existing screen (`id`) or a temporary screen (`reference_id`) must be provided.
            - `id` (string/int64) [maxLen=19, minLen=1, pattern=^[0-9]+$] — Specify the unique ID of the target screen in the wizard flow.
            - `reference_id` (string) [maxLen=50, pattern=\{\{[a-zA-Z0-9]+\}\}] — Specify the temporary identifier used to reference a target screen that is created or updated in the same request.
            - `display_label` (string) [maxLen=255] — Specify the display label of the target screen.
            oneOf:
                additionalProperties: any
                additionalProperties: any
        - `color_palette` (object) — Specify the color palette used for buttons and other visual elements on the wizard canvas.
          - `button_background` (array of string) [maxItems=10] — Specify the list of hex color values used for button backgrounds on the wizard canvas.
            items: [maxLen=7]
      - `screens` (array of object) [maxItems=75] — Specify the screens included in this container for the wizard.
        - `display_label` (string) [maxLen=255] — Specify the display label of the screen as it appears in the wizard UI.
        - `reference_id` (string) [maxLen=50, pattern=\{\{[a-zA-Z0-9]+\}\}] — Specify a temporary identifier used to reference this screen within the same request. Use this to cross-reference the screen in other parts of the request, such as button target screens or chart data connections.
        - `id` (string/int64) [maxLen=19, minLen=1, pattern=^[0-9]+$] — Specify the unique identifier of the screen to update. Refer to the [Get wizard details](wizards.yaml#$.paths./settings/wizards/{id}.get) resource for valid values.
        - `_delete` (boolean) — Specify `true` to delete this existing screen. Applicable only when `id` (an existing screen) is provided.
        - `segments` (array of object) [maxItems=75] — Specify the segments that group fields, text, and buttons on this screen.
          - `_delete` (boolean) — Specify `true` to delete this existing segment. Applicable only when referencing an existing segment via `reference_id`.
          - `sequence_number` (integer/int32) **REQ** — Specify the sequence number that determines the order in which the segment appears within the screen.
          - `display_label` (string) [maxLen=255] — Specify the display label of the segment as shown in the UI.
          - `type` (string) **REQ** [maxLen=50, enum=['composite', 'fields', 'subforms', 'text_label', 'widget', 'buttons']] — Specify the type of segment to include on the screen.
Possible values:
composite - A segment that contains a mix of field elements arranged in columns.
fields - A segment that lists fields directly, referenced by field ID only.
subforms - A segment that contains subform fields, referenced by field ID or API name.
text_label - A segment that displays static text content.
widget - A segment that embeds a widget component.
buttons - A segment that contains navigation or action buttons.
          - `reference_id` (string) [maxLen=50, pattern=\{\{[a-zA-Z0-9]+\}\}] — Temporary identifier used to map this segment within the same request.
          - `name` (string) [maxLen=255] — Specify the name of the segment. Applicable to text_label and buttons segment types.
          - `content` (string) [maxLen=2000] — Specify the static text content to display in this segment. Applicable only for text_label segment types.
          - `tab_traversal` (string) [enum=['left_to_right', 'top_to_bottom']] — Specify the tab traversal direction for keyboard navigation within this segment. Applicable to legacy layouts only.
Possible values:
left_to_right - Tab moves through elements from left to right.
top_to_bottom - Tab moves through elements from top to bottom.
          - `elements` (array of object) [maxItems=200] — Specify the field elements to include in this segment. Applicable for composite-type segments.
            - `sequence_number` (integer/int32) — Specify the position of this element within the segment.
            - `type` (string) **REQ** [maxLen=50, enum=['field', 'query_component', 'segment']] — Specify the type of the element.
Possible values:
field - The element references a CRM field.
query_component - The element references a query component.
segment - The element references another segment.
            - `resource` (object) **REQ** — Specify the resource referenced by this element, identified by its name and unique ID.
              - `name` (string) [maxLen=255] — Specify the API name of the resource.
              - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Specify the unique ID of the resource.
          - `fields` (array of object) [maxItems=75] — Specify the list of fields to include in this segment. For `fields`-type segments, specify `id` directly on the item (only numeric `id` is accepted; `api_name` is not supported for updates). For `subforms`-type segments, specify `id`/`api_name` directly on the item.
            oneOf:
                - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Specify the unique identifier of the field to include in this segment. Refer to the [List fields metadata](fields.yaml#$.paths./settings/fields.get) resource for valid values.
                - `sequence_number` (integer/int32) — Specify the sequence number that determines the position of this field within the segment. Required when adding this field to the segment for the first time.
                - `_delete` (boolean) — Specify whether to remove this field from the segment.
Possible values:
true - Removes this field from the segment.
false - Retains this field in the segment.
                - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Specify the unique identifier of the field to include in this segment. Refer to the [List fields metadata](fields.yaml#$.paths./settings/fields.get) resource for valid values.
                - `api_name` (string) [maxLen=50, pattern=^[A-Za-z][A-Za-z0-9_]*$] — Specify the API name of the field to include in this segment. Refer to the [List fields metadata](fields.yaml#$.paths./settings/fields.get) resource for valid values.
                - `sequence_number` (integer/int32) — Specify the sequence number that determines the position of this field within the segment.
          - `buttons` (array of object) [maxItems=50] — Specify the buttons to display inside this segment. Applicable only for segments of type `buttons`.
            - `id` (string/int64) [maxLen=19, minLen=1, pattern=^[0-9]+$] — Specify the unique identifier of the button. Refer to the [Get wizard details](wizards.yaml#$.paths./settings/wizards/{id}.get) resource for valid values.
            - `reference_id` (string) [maxLen=50, pattern=\{\{[a-zA-Z0-9]+\}\}] — Temporary identifier used to map this button within the same request.
            - `display_label` (string) [maxLen=255] — Specify the display label of the button as it appears in the wizard screen.
            - `sequence_number` (integer/int32) — Specify the position of this button within the segment.
            - `shape` (string) [enum=['square', 'capsule', 'round']] — Specify the shape of the button.
Possible values:
square - A square-shaped button.
capsule - A capsule-shaped button.
round - A round-shaped button.
            - `background_color` (string) [maxLen=7] — Specify the background color of the button as a hex color value.
            - `color` (string) [maxLen=7] — Specify the text color of the button as a hex color value.
            - `type` (string) [enum=['save', 'transition']] — Specify the type of action performed by this button.
Possible values:
save - The button saves the wizard data when clicked.
transition - The button navigates to the target screen when clicked.
            - `category` (string) [enum=['wizard_button', 'custom_button']] — Specify the category of the button.
Possible values:
wizard_button - A built-in wizard navigation or save button.
custom_button - A custom button added to the wizard screen.
            - `visibility` (string) [enum=['hide', 'disable', 'show']] — Specify the visibility behavior of the button.
Possible values:
hide - The button is hidden from the screen.
disable - The button is visible but non-interactive.
show - The button is visible and interactive.
            - `target_screen` (object) — Specify the screen to navigate to when this button is clicked. Must reference an existing screen by its ID or a new screen added in the same request by its reference ID.
            - `profiles` (array) [maxItems=500] — Specify the profiles for which this button is applicable.
            - `resource` (object) [nullable] — Specify the resource associated with the button, if any.
            - `criteria` (object) — Specify the criteria controlling the visibility or behavior of this button.
            - `message` (object) — Specify the message configuration to show when this button performs a save action.
            - `transition` (object) — Specify additional transition configuration for the button, if any.
            - `show_summary_on` (string) [enum=['create', 'create_and_edit', None], nullable] — Specify the event on which a summary screen is shown after this button action.
Possible values:
create - Show the summary when creating a record.
create_and_edit - Show the summary on both create and edit.


Possible values:

- `create` - Show the summary
when creating a record.

- `edit` - Show the summary
when editing a record.

- `create_and_edit` - Show the
summary on both create and
edit.
            - `_delete` (boolean) — Specify `true` to delete this existing button. Applicable only when `id` (an existing button) is provided.
            oneOf:
                additionalProperties: any
                additionalProperties: any
          - `widget` (object) — Specify the widget resource linked to this segment. Required when the segment type is set to `widget`.
            - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Specify the unique numeric identifier of the widget.
            - `name` (string) [maxLen=255] — Specify the name of the widget.
        - `conditional_rules` (array of object) [maxItems=50] — Specify the conditional rules to be evaluated on this screen.
          - `query_id` (string/int64) [maxLen=19, minLen=1, pattern=^[0-9]+$] — Specify the unique identifier of an existing conditional rule to update in place. Omit this to add a new conditional rule.
          - `_delete` (boolean) — Specify `true` to delete this existing conditional rule. Applicable only when `query_id` is provided.
          - `execute_on` (string) [maxLen=50] — Specify the event on which the conditional rule executes.
Possible values:
create - Execute the rule when a record is created.
edit - Execute the rule when a record is edited.
create_edit - Execute the rule on both record creation and editing.
          - `criteria` (object) — Specify the criteria expression to be evaluated for this conditional rule.
            - `comparator` (string) **REQ** [maxLen=50] — Specify the comparator operator to use when evaluating the criteria expression for this conditional rule.
            - `field` (object) **REQ** — Specify the field against which the criteria expression is evaluated for this conditional rule.
              - `api_name` (string) [maxLen=50, pattern=^[A-Za-z][A-Za-z0-9_]*$] — Specify the API name of the field used in the criteria evaluation. Refer to the [List fields metadata](fields.yaml#$.paths./settings/fields.get) resource for valid values.
              - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Specify the unique identifier of the field used in the criteria evaluation. Refer to the [List fields metadata](fields.yaml#$.paths./settings/fields.get) resource for valid values.
            - `type` (string) **REQ** [maxLen=50] — Specify the type of criteria to apply when evaluating the conditional rule.
            - `value` (string) **REQ** [maxLen=255] — Specify the value to compare against the field when evaluating the criteria expression for this conditional rule.
          - `actions` (array of object) [maxItems=50] — Specify the list of actions to execute when the conditional rule criteria is satisfied.
            - `type` (string) **REQ** [maxLen=50, enum=[6 values]] — Specify the type of action to perform on the field or segment.
Possible values:
show_fields - Shows the specified fields on the screen.
show_subforms - Shows the specified subforms on the screen.
set_mandatory - Sets the specified field as mandatory.
show_text_component - Shows a text component on the screen.
set_value - Sets a value on the specified field.
set_lock - Locks the specified field or segment to prevent edits.
            - `field` (object) — Specify the field that this action targets. Either the field or the segment must be provided.
            - `segment` (object) — Specify the segment that this action targets. Either an existing segment ID or a reference_id must be provided.
            - `value` (string) [maxLen=2000] — Specify the value to set on the field when using the set_value action type. This property is ignored for all other action types.
            - `exempted_profiles` (array) [maxItems=500] — Specify the profiles for which this action should not be applied when using lock-type actions.
            - `exempted_portal_user_types` (array) [maxItems=500] — Specify the portal user types for which this action should not be applied when using lock-type actions.
            oneOf:
                additionalProperties: any
                additionalProperties: any
                additionalProperties: any

**Responses:**

- **200**: Returns the result of the wizard update operation, including the status, response code, message, and unique ID of the updated wizard. [application/json]
    > Represents the response body returned after a successful wizard update operation, containing the status, code, message, and identifier of the updated wizard.
    - `wizards` (array of object) [maxItems=1] **REQ** — Represents the list of update results for the wizard.
      - `status` (string) **REQ** [enum=['success']] — Indicates the status of the wizard update operation.
Possible values:
success - The wizard was updated successfully.
      - `code` (string) **REQ** [enum=['SUCCESS']] — Represents the response code indicating the outcome of the wizard update request.
Possible values:
SUCCESS - The wizard was updated successfully.
      - `message` (string) **REQ** [maxLen=255, enum=['wizard updated successfully']] — Represents the message describing the result of the wizard update request.
Possible values:
wizard updated successfully - The wizard was updated without errors.
      - `details` (object) **REQ** — Represents the identifiers associated with the updated wizard.
        - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique ID of the updated wizard.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **400**: The wizard update payload contains invalid data. Resolution: The request body must be corrected to ensure all fields conform to the expected data types, formats, and dependency constraints. [application/json]
    > Represents the error response body returned when the wizard update request fails validation, containing one error object per wizard payload submitted.
    - `wizards` (array of object) [maxItems=100] **REQ** — Represents the list of validation errors returned for the wizard update request, with one error object per wizard payload submitted.
      oneOf:
          - `status` (string) **REQ** [enum=['error']] — Indicates the outcome of the wizard update operation for this record.
Possible values:
error - The wizard update failed due to a validation error.
          - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code for the validation failure.
Possible values:
INVALID_DATA - Indicates that one or more fields in the wizard payload contain invalid data.
          - `message` (string) **REQ** [maxLen=255] — Represents the error message describing the validation failure.
          - `details` (object) **REQ** — Represents the additional error details of the exact fields that vary depending on the error code.
            - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field or entity that is invalid or missing in the wizard update request.
            - `json_path` (string) **REQ** [maxLen=2000] — Represents the JSON path expression pointing to the invalid or missing value in the request body.
            - `expected_data_type` (string) [maxLen=50] — Represents the data type that was expected for the invalid value in the request, for example, boolean or bigint.
            - `regex` (string) [maxLen=255] — Represents the regular expression pattern that the value was expected to match, when applicable.
            - `resource_path_index` (integer/int32) — Represents the zero-based index of the resource in the path when the validation error refers to a specific resource path position.
            - `id` (string/int64) [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the identifier of the field or element that caused the validation error.
            - `dependee` (object) — Represents the field on which the current field depends in a dependency validation error.
              - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the dependee field on which the current field depends in a dependency validation error.
              - `json_path` (string) **REQ** [maxLen=2000] — Represents the JSON path expression locating the dependee field in the request body.
          - `status` (string) **REQ** [enum=['error']] — Indicates that the operation failed.
Possible values:
error - The request encountered an error and was not processed successfully.
          - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code identifying the type of validation failure.
Possible values:
INVALID_DATA - The request contains a field value that is not valid for the specified field.
          - `message` (string) **REQ** [maxLen=255] — Represents the description of the validation error.
          - `details` (object) **REQ** — Represents additional error details for the invalid data validation failure, including the list of accepted values for the field.
            - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field that received an invalid value.
            - `json_path` (string) **REQ** [maxLen=2000] — Represents the JSON path expression pointing to the invalid field in the request body.
            - `supported_values` (array of string) [maxItems=50] **REQ** — Represents the list of accepted values for the field that received an invalid value.
              items: [maxLen=255]
          - `status` (string) **REQ** [enum=['error']] — Indicates that the operation failed.
Possible values:
error - The request was not processed successfully due to a validation error.
          - `code` (string) **REQ** [enum=['MANDATORY_NOT_FOUND']] — Represents the error code indicating a required field or parameter was not found in the request.
Possible values:
MANDATORY_NOT_FOUND - A required field or parameter is missing from the request.
          - `message` (string) **REQ** [maxLen=255] — Represents the description of the validation error.
          - `details` (object) **REQ** — Represents the additional error details of the exact fields that vary depending on the error code.
            - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field or entity that is invalid or missing.
            - `json_path` (string) **REQ** [maxLen=2000] — Represents the JSON path expression pointing to the invalid or missing value in the request body.
            - `expected_data_type` (string) [maxLen=50] — Represents the expected data type for the offending value, such as boolean or bigint.
            - `regex` (string) [maxLen=255] — Represents the regular expression pattern that the value was expected to match, when applicable.
            - `resource_path_index` (integer/int32) — Represents the zero-based index of the resource in the path when the error refers to a specific resource path position.
            - `dependee` (object) — Represents the field on which the current field depends in a dependency validation error.
              - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the dependee field.
              - `json_path` (string) **REQ** [maxLen=2000] — Represents the JSON path of the dependee field in the request body.
          - `status` (string) **REQ** [enum=['error']] — Indicates that the operation failed.
Possible values:
error - The request was not processed successfully.
          - `code` (string) **REQ** [enum=['NOT_ALLOWED']] — Represents the error code indicating that the requested operation is not allowed.
Possible values:
NOT_ALLOWED - The requested operation is not permitted for the specified resource.
          - `message` (string) **REQ** [maxLen=255] — Represents the description of the NOT_ALLOWED validation error.
          - `details` (object) **REQ** — Represents the additional error details of the exact fields that vary depending on the error code.
            - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field or entity that is invalid or not allowed.
            - `json_path` (string) **REQ** [maxLen=2000] — Represents the JSON path expression pointing to the invalid or missing value in the request body.
            - `expected_data_type` (string) [maxLen=50] — Represents the expected data type for the offending value, such as boolean or bigint.
            - `regex` (string) [maxLen=255] — Represents the regular expression pattern that the value was expected to match, when applicable.
            - `resource_path_index` (integer/int32) — Represents the index of the resource in the path when the error refers to a specific resource path index.
            - `dependee` (object) — Represents the field on which the current field depends in a dependency validation error.
              - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the dependee field.
              - `json_path` (string) **REQ** [maxLen=2000] — Represents the JSONPath of the dependee field in the request body.
          - `status` (string) **REQ** [enum=['error']] — Indicates that the operation failed.
Possible values:
error - The request was not processed successfully.
          - `code` (string) **REQ** [enum=['DEPENDENT_MISMATCH']] — Represents the error code returned when a dependent field mismatch is detected during validation.
Possible values:
DEPENDENT_MISMATCH - The value provided for a field does not match the expected value of its dependent field.
          - `message` (string) **REQ** [maxLen=255] — Represents the error message describing the validation issue that caused the dependent mismatch failure.
          - `details` (object) **REQ** — Represents the additional error details of the exact fields that vary depending on the error code.
            - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the field or entity that is invalid or missing.
            - `json_path` (string) **REQ** [maxLen=2000] — Represents the JSON path expression pointing to the invalid or missing value in the request body.
            - `expected_data_type` (string) [maxLen=50] — Represents the expected data type for the offending value (for example, 'boolean', 'bigint').
            - `regex` (string) [maxLen=255] — Represents the regular expression pattern that the value was expected to match, when applicable.
            - `resource_path_index` (integer/int32) — Represents the zero-based index of the resource in the path to which the error applies, when the error refers to a specific resource path position.
            - `dependee` (object) — Represents the field on which the current field depends in a dependency validation error.
              - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the dependee field.
              - `json_path` (string) **REQ** [maxLen=2000] — Represents the JSONP path expression of the dependee field in the request body.
          - `status` (string) **REQ** [enum=['error']] — Indicates that the update operation failed for this wizard entry.
Possible values:
error - The operation encountered an error and did not complete successfully.
          - `code` (string) **REQ** [enum=['INVALID_DATA']] — Represents the error code indicating an invalid data validation failure.
Possible values:
INVALID_DATA - The request contains invalid data.
          - `message` (string) **REQ** [maxLen=255] — Represents the error message describing the validation failure.
          - `details` (object) **REQ** — Represents additional error details for the INVALID_DATA error variant in which the api_name field is absent. The exact fields present vary depending on the specific validation failure.
            - `api_name` (string) [maxLen=255] — Represents the API name of the field involved in the error. This field is not present in this INVALID_DATA error variant.
            - `json_path` (string) **REQ** [maxLen=2000] — Represents the JSON path expression pointing to the invalid or missing value in the request body.
            - `expected_data_type` (string) [maxLen=50] — Represents the expected data type for the field value that caused the validation error, such as 'boolean' or 'bigint'.
            - `regex` (string) [maxLen=255] — Represents the regular expression pattern that the value was expected to match, when applicable.
            - `resource_path_index` (integer/int32) — Represents the zero-based index of the resource in the path when the error refers to a specific resource path element.
            - `dependee` (object) — Represents the field on which the current field depends, included when the error is caused by a dependency validation failure.
              - `api_name` (string) **REQ** [maxLen=255] — Represents the API name of the dependee field in the dependency validation error.
              - `json_path` (string) **REQ** [maxLen=2000] — Represents the JSON path expression pointing to the dependee field in the request body.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **401**: The access token does not include the required scope, or the token is invalid or expired. Resolution: A new access token must be generated with the required scope for this API, or the token must be refreshed before retrying the request. [application/json]
    > Represents the error response returned when authentication credentials are missing or invalid. Contains one of two error variants: an OAuth scope mismatch or an invalid token.
    oneOf:
        - `code` (string) **REQ** [enum=['OAUTH_SCOPE_MISMATCH']] — Represents the error code returned when the OAuth token does not include the required scope for this API.
Possible values:
OAUTH_SCOPE_MISMATCH - The access token does not include the required scope to perform this operation.
        - `details` (object) **REQ** — Represents an empty object returned when the OAuth scope does not match the required scope for this API.
        - `message` (string) **REQ** [maxLen=255] — Represents the error message describing why the request was rejected due to an OAuth scope mismatch.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the response.
Possible values:
error - Indicates that the request failed due to an authentication error.
        - `code` (string) **REQ** [enum=['INVALID_TOKEN']] — Represents the error code returned when the access token is invalid or has expired.
Possible values:
INVALID_TOKEN - Indicates that the OAuth access token provided is invalid or has expired.
        - `details` (object) **REQ** — Represents an empty object returned when the OAuth token provided is invalid or has expired.
        - `message` (string) **REQ** [maxLen=255] — Represents the error message describing why the request was rejected due to an invalid or expired OAuth token.
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the response.
Possible values:
error - Indicates that the request failed due to an authentication error.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **403**: Permission denied to update wizards. Resolution: The CRM administrator must grant the required wizard settings permission to the user's profile. [application/json]
    > Represents the error response returned when the authenticated user's CRM profile does not have permission to update wizards.
    - `code` (string) **REQ** [enum=['NO_PERMISSION']] — Represents the error code returned when the user lacks permission to update wizards.
Possible values:
NO_PERMISSION - Indicates that the user's CRM profile does not have the required permission to perform this operation.
    - `details` (object) **REQ** — Represents additional details about the permission error, including the list of required permissions.
      - `permissions` (array of string) [maxItems=50] **REQ** — Represents the list of CRM permissions required to perform the update wizard operation.
        items: [maxLen=255]
    - `message` (string) **REQ** [maxLen=255] — Represents the error message describing why the permission was denied.
    - `status` (string) **REQ** [enum=['error']] — Represents the status of the response.
Possible values:
error - Indicates that the request failed due to insufficient permissions.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **404**: The request URL does not match a valid wizard endpoint pattern. Resolution: The request URL must be verified to ensure it conforms to a valid endpoint pattern. [application/json]
    > Represents the error response returned when the requested wizard resource cannot be found due to an invalid URL pattern.
    oneOf:
        - `status` (string) **REQ** [enum=['error']] — Represents the status of the response. Possible values:
error - Indicates that the request failed.
        - `code` (string) **REQ** [enum=['INVALID_URL_PATTERN']] — Represents the error code for the response.
Possible values:
INVALID_URL_PATTERN - Indicates that the request URL does not match a valid endpoint pattern.
        - `message` (string) **REQ** [maxLen=255] — Represents the error message describing the issue with the request URL.
        - `details` (object) **REQ** — Represents the additional information about the error, if available.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

**Scopes:** ZohoCRM.settings.wizards.UPDATE
