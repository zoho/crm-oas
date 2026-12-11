# GET /settings/client_script_pages
**Operation:** `getClientScriptPages` — Get Client Script Pages
> To retrieve the list of Zoho CRM pages that support client scripts, including details such as the unique page ID, page type, associated module, and page name.

**Parameters:**
- `include` (query, string, optional) [enum=['$snippet_count']]: Specify the additional data to include in the response. When set to `snippet_count`, the response includes the number of code snippets associated with each client script.
- `include_inner_details` (query, string, optional) [enum=['selectors.canvas.view_type']]: Specify whether to include additional details, such as view_type, in the response for canvas-related client script pages.

**Responses:**

- **200**: Returns the list of CRM pages that support client scripts. Each object in the response represents a page where client scripts can be configured, and includes details such as the unique page ID, page type, module information, and page name. — Schema: `GetclientscriptpagesResponse200` [application/json]
    > Represents a success response containing the list of client script pages available in the CRM account. Each object in the response represents a page where client scripts can be configured, including details such as the unique page ID, page type, module information, and page name.
    schema: `GetclientscriptpagesResponse200`
    - `client_script_pages` (array of object `GETClientScriptPagesNested1`) [minItems=1, maxItems=100] **REQ** — Represents the list of client script pages available in the CRM account. Each object in the array represents a page where client scripts can be configured, including details such as the unique page ID, page type, module information, and page name.
      schema: `GETClientScriptPagesNested1`
      - `consolidated_code_url` (string) **REQ** [maxLen=500] — Represents the URL of the consolidated code file containing all client scripts associated with the page.
      - `static_resources` (array of object `GETStaticResourcesNested`) [minItems=1, maxItems=200] **REQ** — Represents the list of static resources associated with the client script page.
        schema: `GETStaticResourcesNested`
        - `name` (string) **REQ** [maxLen=50] — Represents the name of the static resource.
        - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the static resource.
      - `$snippet_count` (integer/int32) — Represents the number of client script snippets associated with the page.
      - `definition` (string) **REQ** [maxLen=30] — Represents the definition type of the CRM page to which the client script is attached.
      - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the client script page.
      - `selectors` (object `GETSelectorsNested1`) — Represents the selector configuration for a client script page, specifying the module, layout, canvas, and wizard to which the script is scoped.
        schema: `GETSelectorsNested1`
        - `layout` (object `GETLayoutNested`) — Represents a CRM layout reference, including its API name, display label, and unique identifier.
          schema: `GETLayoutNested`
          - `display_label` (string) **REQ** [maxLen=50] — Represents the display label of the layout.
          - `api_name` (string) **REQ** [maxLen=50] — Represents the API name of the layout.
          - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the layout.
        - `canvas` (object `GETCanvasNested`) — Represents a canvas configuration associated with a client script page in Zoho CRM, including its identifier, name, and view type.
          schema: `GETCanvasNested`
          - `name` (string) **REQ** [maxLen=50] — Represents the name of the canvas.
          - `view_type` (string) **REQ** [maxLen=50, nullable] — Represents the view type of the canvas.
          - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the canvas.
        - `module` (object `GETModuleNested`) **REQ** — Represents a CRM module associated with a client script, including its API name, display label, and unique identifier.
          schema: `GETModuleNested`
          - `display_label` (string) **REQ** [maxLen=50] — Represents the display label of the CRM module.
          - `api_name` (string) **REQ** [maxLen=50] — Represents the API name of the CRM module.
          - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the CRM module.
        - `wizard` (object `GETWizardNested`) — Represents a wizard associated with a client script page, including its identifier and name.
          schema: `GETWizardNested`
          - `name` (string) **REQ** [maxLen=50] — Represents the name of the wizard.
          - `id` (string/int64) **REQ** [maxLen=19, minLen=1, pattern=^[0-9]+$] — Represents the unique identifier of the wizard.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **204**: Indicates that the request was processed successfully, but no client script pages were found to return.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **400**: The request cannot be processed. Resolution: The request must use a supported domain and include valid parameters and parameter values. [application/json]
    > Represents the error response returned when the request cannot be processed. The response is one of the following:
DomainNotSupportedErrorResponse - API not supported for selected domains.
InvalidRequestErrorResponse - Error response when the request cannot be processed due to an invalid method, parameter, or parameter values.
    oneOf:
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

**Scopes:** ZohoCRM.settings.client_scripts.READ
