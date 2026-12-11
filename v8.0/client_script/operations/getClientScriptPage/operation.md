# GET /settings/client_script_pages/{clientScriptPageId}
**Operation:** `getClientScriptPage` — Get a Client Script Page by ID
> To retrieve the details of a specific client script page in your Zoho CRM organization using its unique page ID. A client script page represents a CRM UI context where client scripts can be configured and executed, such as module create pages, edit pages, detail pages, or other supported interfaces. The response includes the page metadata such as the page name, definition, and module details.

**Parameters:**
- `include_inner_details` (query, string, optional) [enum=['selectors.canvas.view_type']]: Specify whether to include additional details, such as view_type, in the response for canvas-related client script pages.
- `clientScriptPageId` (path, string, required) [maxLen=255]: Specify the unique ID of the client script page for which you want to perform the operation.

**Responses:**

- **200**: Returns the details of the specified client script page, including its unique page ID, page type, module information, and page name. — Schema: `GetclientscriptpagesResponse200` [application/json]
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

- **204**: Indicates that the request was processed successfully but no client script page data was found for the specified page ID.
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

- **400**: The request is not supported for the requesting user or domain. Resolution: The API is not supported for client portal users or selected domains; the request must be made using a supported user type and domain. [application/json]
    > Represents a bad request error response. Contains one of the following error variants:
ClientPortalUserNotSupportedErrorResponse - API not supported for client portal users.
DomainNotSupportedErrorResponse - API not supported for selected domains.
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
  Headers:
    - `X-API-CREDITS-REMAINING` (string)

**Scopes:** ZohoCRM.settings.client_scripts.READ
