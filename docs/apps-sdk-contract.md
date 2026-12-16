# MCP, MCP Apps and host contract

Use this reference when changing validation or widget behaviour. Keep the numbered sections stable because code comments cite them.

- `[docs:…]` identifies an upstream requirement or specification.
- `[observed]` identifies behaviour seen during testing.
- `[implementation]` describes what Ritmo does today.

A passing local fixture verifies Ritmo behaviour, not host approval.

Sources: [MCP HTTP authorization](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization), [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview), [MCP Apps 2026-01-26 specification](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx), [OpenAI reference](https://developers.openai.com/plugins/reference), [OpenAI server guide](https://developers.openai.com/plugins/build/mcp-server), [OpenAI UI guide](https://developers.openai.com/plugins/build/chatgpt-ui), [OpenAI submission](https://developers.openai.com/plugins/deploy/submission), [OpenAI maintenance](https://developers.openai.com/plugins/deploy/app-review#continuous-review-and-tool-updates), and [Claude connector review](https://claude.com/docs/connectors/building/review-criteria). They were reviewed during toolkit development; recheck upstream sources before changing a rule or releasing against a new host contract.

## 1. Transport and server initialization

[docs:server] Ritmo supports Streamable HTTP MCP at a stable endpoint. Initialization exposes capabilities and optional server-wide instructions. Ordinary public review of a remote MCP server needs a reachable production endpoint; the loopback example is a local fixture only. OpenAI's separate plugin-template review exception and desktop-only submission path are described in §8. Ritmo does not package or validate these paths. See the OpenAI server/submission sources above.

[observed] Some host scanners have rejected the otherwise protocol-permitted GET 405 response. The transport diagnostic records this compatibility distinction; it does not rewrite the MCP standard. CORS, Origin validation, session handling, request bounds and error hygiene matter independently of the model or UI. `doctor` probes those behaviors. Tool metadata cannot replace backend authorization.

## 2. Tool descriptors

[docs:reference] Tools need narrow names/descriptions, object input schemas, accurate read-only/destructive/open-world annotations, and applicable authentication declarations. A title helps permission/review UI. An output schema, when provided, describes the returned structured content. ChatGPT compatibility may mirror `securitySchemes` in `_meta`. These fields are declarations, not proof of implementation behavior.

[docs:apps] Standard UI links use `_meta.ui.resourceUri` and `_meta.ui.visibility`; `openai/outputTemplate` and `openai/widgetAccessible` are compatibility fields. OpenAI-specific invocation status strings are limited to 64 characters. Prefer portable keys when supported.

[docs:authorization] HTTP authorization uses protected-resource and authorization-server discovery, authorization code with PKCE, resource indicators and bearer tokens. Pre-registration and advertised dynamic registration are supported approaches; DCR is not guaranteed by every server. Tokens must remain bound to the intended resource.

[implementation] Ritmo implements explicit browser login, S256 PKCE, loopback callback state checking, endpoint/account/client-bound keychain persistence, refresh and invalidation. HTTPS is required outside loopback. Redirects and issuer changes are rejected. Ordinary commands never open a login browser implicitly. Client-ID metadata documents, device code and client-credentials grants are unsupported. Custom headers contain environment/keychain references, never literals. See [authentication](authentication.md). Recorded acceptance includes Lenny's Data OAuth and GitHub registered-client OAuth resource reads and installed CLI validation. Other provider configurations still need their own checks.

## 3. Widget resources

[docs:apps, docs:reference] Register a `ui://` resource and return HTML with `text/html;profile=mcp-app`. `text/html+skybridge` is legacy. Standard resource metadata lives in `_meta.ui`, including domain, CSP and border preference. Declare external resource/connect/frame origins explicitly. ChatGPT retains legacy widget metadata aliases and its own external redirect-domain extension.

[docs:widget-origin] The [widget-origin migration guide](https://developers.openai.com/plugins/guides/widget-origin-migration) and [resource metadata reference](https://developers.openai.com/plugins/reference#component-resource-meta-fields), retrieved automatically on December 2, 2026, ask remote MCP apps registered with ChatGPT to update origin dependencies before December 15. The generated origin is `https://mcp-endpoint-<hash>.web-sandbox.oaiusercontent.com`, where `<hash>` is the first 32 lowercase hexadecimal characters of SHA-256 over the exact configured MCP URL's UTF-8 bytes. Do not normalize the URL or follow redirects before hashing. Identical endpoints share an origin across registrations; path, trailing-slash and query changes can change it. Direct Codex Desktop connections use registration-based origins instead.

[docs:widget-origin] Keep `_meta.ui.domain` or the legacy `openai/widgetDomain` metadata set to the app domain. It remains required for UI submission and supports link handling; after migration it does not select the sandbox subdomain. The host wrapper's `data-mcp-app-origin-generated` contains the future full origin, which can differ from the active iframe during migration. Its presence does not prove migration, and its absence does not prove an app is unaffected.

[docs:widget-origin] Add the generated origin alongside the existing origin in applicable API CORS, embedded-page `frame-ancestors`, third-party restrictions and code checks. Widget CSP destination lists do not configure API CORS or an embedded page's ancestor policy; every ancestor must be permitted by that page's response header. Retain existing origins during transition, test fresh browser storage and backend state restoration, then verify real requests and embedded rendering with the new iframe origin before retiring old entries. Origin-bound storage does not migrate. If the configured endpoint changes later, update dependent allowlists before switching.

[docs:widget-origin] The migration guide's December 15 clarification makes the CORS check concrete: inspect a widget request's `Origin`, then compare any preflight request and response headers. A successful `OPTIONS` status alone does not prove the browser will allow an upload. `Access-Control-Allow-Origin` must allow the new origin; for methods other than `GET`, `HEAD` and `POST`, `Access-Control-Allow-Methods` must allow the requested method. `Access-Control-Allow-Headers` must allow every requested header, including checksum headers. Confirm the browser sends the actual request, its response also permits the origin, and the widget can read the response and display the expected result.

[implementation] The `widget/domain` remediation now asks for the app domain rather than the widget's serving origin. Ritmo's local simulator does not reproduce ChatGPT's generated-origin migration or verify production CORS, nested-page ancestor policies, third-party settings or browser storage continuity. No migration success or platform approval is established by local checks; human policy review and actual-host verification remain pending.

[docs:maintenance] Rechecked September 22, 2026: OpenAI periodically scans published tools. Deleted tools are removed when detected; new and changed definitions become available after automated checks. A held update keeps the previous definition live, so keep your server compatible with it. See [continuous review](https://developers.openai.com/plugins/deploy/app-review#continuous-review-and-tool-updates).

[implementation] Ritmo's manifest comparison identifies metadata changes. It cannot prove that an updated server or widget remains compatible with a published definition.

[observed] Hosts have served cached widget bytes behind a stable resource URI. Content-versioned URIs are useful when the contract changes, but the observation does not establish indefinite caching or mandatory URI churn for every compatible content fix.

[docs:draft] The [MCP draft caching specification](https://modelcontextprotocol.io/specification/draft/server/utilities/caching), checked 2026-09-12, places nonnegative integer `ttlMs` and `cacheScope` (`public` or `private`) on cacheable result envelopes. It is draft guidance, not a universal stable-protocol requirement.

[observed] A ChatGPT resource read was rejected without those envelope fields on 2026-09-12; the failing negotiation was not captured. Ritmo checks them as dated observed compatibility in its ChatGPT profile. Portable-profile absence remains informational/unverified. Content-entry or `_meta` fields do not supply envelope hints. A `public` value does not prove that data is independent of caller identity.

## 4. Tool results

[docs:reference] `content` and `structuredContent` are model-visible. Result `_meta` is widget-only. `structuredContent` must match a declared output schema. `isError` signals a tool failure. Ritmo removes `_meta` before sending tool results to the model and checks for accidental duplication of hidden fields in visible data. If a server also places a secret in `content`, calling it hidden metadata cannot protect it.

## 5. Client-provided metadata and identity

[docs:reference] ChatGPT-specific hints can include `openai/subject`, `openai/session`, organization, locale, user agent and location. Hints can be missing or forged; never grant access or ownership from them. Ritmo can emulate subject/session continuity for the ChatGPT profile and omits these identity hints for the portable profile. These synthetic identifiers are not OAuth account identity.

## 6. Widget-to-host bridge

[docs:apps] Portable UI uses JSON-RPC over `postMessage`. Request `ui/initialize`, wait for the response, then send `ui/notifications/initialized` before receiving tool notifications. Relevant operations include tool calls, resource reads, open-link, messages, model-context updates, display-mode requests, size and teardown notifications. Host context supplies theme, sizing and related capabilities.

[docs:reference] The [OpenAI reference](https://developers.openai.com/plugins/reference), retrieved by the automated monitor on November 18, 2026, now directs new MCP apps to the MCP Apps UI and OpenAI MCP extensions specifications. It describes `window.openai` as legacy and reserves its use for capabilities outside those specifications. Human verification and actual-host acceptance remain pending.

[docs:reference] ChatGPT's `window.openai` compatibility API exposes tool input/output, widget-only metadata, widget state, theme and display information. Feature-detect optional methods such as `callTool`, `setWidgetState`, `sendFollowUpMessage`, `requestDisplayMode`, `notifyIntrinsicHeight`, file access and external-link operations.

[implementation] Ritmo exposes a compatibility result envelope with `status`, `call_tool_result`, `mcp_tool_result` and the bare result. The precise top-level metadata shape across every real client is unverified. Optional state echo and height clipping reproduce observed behaviors. The shim approximates host CSS variables and sandbox conditions; it is not a complete host emulator.

## 7. Model behavior and simulation fidelity

[implementation] Ritmo calls OpenAI Chat Completions with a small local system prompt plus MCP server instructions. ChatGPT has its own routing, instructions and tool-selection behavior. Direct/indirect/negative prompts can therefore differ between simulation and a host. Prompt tests exercise expected interactions but do not certify production routing or safety. Record actual-host acceptance separately.

## 8. OpenAI submission

[docs:submission] Prepare a plugin ZIP with listing details and applicable MCP/skills configuration, production MCP access, appropriate reviewer access, prompts, test cases, release notes, and applicable attestations. See [OpenAI's submission guide](https://developers.openai.com/plugins/deploy/submission). Keep private reviewer credentials and sign-in instructions in the secure portal fields, outside the ZIP.

**Current portal requirements and Ritmo coverage**

[docs:submission-auth] The [submission authentication guide](https://developers.openai.com/plugins/deploy/submission#configure-authentication-for-submission), [package authentication reference](https://developers.openai.com/plugins/build/plugins#configure-mcp-authentication), and [incomplete-authentication error guidance](https://developers.openai.com/plugins/deploy/submission-errors#incomplete-mcp-authentication), retrieved automatically on December 8, 2026, require explicit authentication settings before uploading a new public submission with a fixed remote MCP URL. Declare the stable public HTTPS server URL and `extensions["com.openai"].auth` on its server entry in root `mcp.json` (Agent Plugins) or `.mcp.json` (Codex), not in the plugin manifest's OpenAI extension.

[docs:submission-auth] Set `auth.type` to `none`, `oauth`, or `mixed` according to the server's actual access model. For `oauth` and `mixed`, provide `authorizationUrl`, `tokenUrl`, and `client.mode` even when discovery metadata supplies them. DCR additionally requires `registrationUrl`; a `provided` client requires `client.clientId`. For `dcr` and `cimd`, the `client` object contains only `mode`. Use absolute HTTPS URLs without embedded credentials or fragments for the server and all OAuth/OIDC endpoints, including optional endpoints. This supersedes the earlier upload guidance allowing discovery to supply omitted endpoints. Local development and desktop-only servers are outside these upload requirements; eligible plugin templates may omit endpoints that vary by customer.

[docs:submission-auth] Public remote submissions do not support API keys, fixed bearer tokens or nonempty server `headers`. Do not label a protected server `none`. Keep client secrets and private signing keys out of the ZIP: the guide directs users to enter them in the dashboard when prompted, including signing keys for `private_key_jwt`. Register the dashboard callback with the OAuth provider. Correct incomplete settings in the MCP file and re-upload, then inspect the saved settings; an upload may retain an existing OAuth client. The documented `mcp_auth_incomplete` error covers missing settings and unsupported methods. These are documentation requirements; the monitor has not exercised upload validation or the credential-entry flow.

[implementation] Ritmo's local `server.auth` configuration and OAuth discovery are separate from OpenAI's package authentication declaration. `package` does not emit or validate this portal MCP manifest, and local bearer/header support does not establish public-submission eligibility. Prepare and review the manifest separately; do not impose the public-upload endpoint requirements on local MCP discovery. Human policy review and actual portal acceptance remain pending.

[docs:templates] The November 30, 2026 automated retrieval of [Package plugin templates](https://developers.openai.com/plugins/build/plugins#package-plugin-templates) limits this path to trusted developers with an established OpenAI relationship. A template package declares exactly one remote MCP server in `mcp.json`, with a nonempty list of distinct HTTPS `extensions.com.openai.urlTemplates` and a concrete HTTPS `url` matching one pattern. Do not mix ordinary and templated declarations. Each pattern uses at least one named placeholder, with names unique within that pattern, starting with a letter and containing only letters, digits or underscores; wildcards and regular expressions are not supported.

[docs:templates] The example URL is illustrative: OpenAI does not connect to or verify it during review, and it need not have a running deployment or reviewer credentials. This supersedes the earlier remote-review guidance requiring a working example endpoint. Users or Enterprise workspace administrators supply the actual endpoint at activation; authentication discovery uses that endpoint. Template authentication is OAuth, with explicit instance settings taking precedence over template defaults, then endpoint-discovered defaults. Empty scope lists and `false` values remain meaningful. Never package credentials. Published template updates propagate shared icon, description and skills to instances; local edits and draft uploads do not.

[implementation] Ritmo checks concrete endpoints and exports draft submission materials. It has no `urlTemplates` package model, template eligibility check or configured-instance workflow. Do not apply the illustrative-URL exception to ordinary remote submissions or treat a successful endpoint check as template validation. Human policy verification and actual template-portal acceptance remain pending.

[docs:submission] The November 24, 2026 automated retrieval of the [submission guide](https://developers.openai.com/plugins/deploy/submission) adds a maximum of 25 discovery terms in the optional `keywords` array when submitting a plugin or an update for public distribution. Ritmo's configuration and draft package export do not expose this plugin metadata field or validate its count. Check the uploaded plugin metadata separately; local validation does not enforce this limit. Human policy verification and actual portal validation remain pending.

[docs:submission] The official [submission guide](https://developers.openai.com/plugins/deploy/submission), retrieved by the automated monitor on October 10, 2026, specifies exactly five positive and three negative cases for initial MCP review, a demo-recording URL, and all four website/support/privacy/terms URLs. Uploads may contain partial case lists; this does not satisfy final review requirements. Skills-only plugins do not need MCP review cases or a demo recording.

[docs:submission] The November 6, 2026 automated retrieval of the same guide removes `interface.screenshots` from its field table and package examples, along with the earlier optional-screenshot wording. The official documentation mirror also removes screenshot dimensions, per-prompt guidance and screenshot-specific submission errors. This documents removal of the guidance, not proof that the portal rejects existing screenshot fields or packages. Actual portal behavior remains unverified; do not infer a new screenshot prohibition or delete existing assets from this change alone.

[docs:guidelines] The official [plugin guidelines](https://developers.openai.com/plugins/plugin-guidelines), retrieved on October 10, 2026, require explicit boolean `readOnlyHint`, `destructiveHint`, and `openWorldHint` annotations, but no longer require annotation justifications. Removing the justification requirement does not remove the requirement to declare accurate annotations.

[docs:guidelines, docs:submission] The November 18, 2026 automated retrieval reorganizes the [plugin guidelines](https://developers.openai.com/plugins/plugin-guidelines) into numbered sections. Annotation requirements are in §6.3. Detailed input, response, chat-context and location guidance now lives in [Security & Privacy](https://developers.openai.com/plugins/guides/security-privacy#data-handling). Iframe domain ownership, CSP and review details now live in the [UI build guide](https://developers.openai.com/plugins/build/chatgpt-ui#content-security-policy-csp). The submission guide explicitly asks iframe users to explain each embedded page's function, necessity and domain ownership. Keep these source locations when assessing local validation findings.

[docs:guidelines] The same retrieval adds a category-selection requirement tied to the plugin's primary function and says previously approved plugins may be removed for failing to respond promptly to OpenAI communications. Fair-play wording now covers plugin behavior broadly. These obligations require human review of the listing and operation. The automated policy monitor checks only four excerpts and now also fails to locate the former description heading after its consolidation into §6.1. Its drift exit requires investigation and does not verify the full guidelines. Human policy verification remains pending.

[implementation] Ritmo currently checks minimum test counts, reports excess cases as informational, warns below three screenshots, still warns about missing annotation justifications, and treats some website/support fields as recommendations. Its schema has no demo-recording field and does not cover all portal fields or limits. These are known gaps against the retrieved guidance: screenshot/justification warnings do not establish a current OpenAI requirement, and passing local checks does not establish final submission readiness.

[docs:submission] The documented workflow starts with a ZIP upload, then separate metadata/skills and MCP checks. Package-managed fields require an updated ZIP; reviewer access is entered separately in Review details. Review submission requires policy attestations, and approval is followed by an explicit publish action. This source refresh is automated documentation evidence, not human policy verification or a completed end-to-end submission test. Human verification remains pending.

[docs:maintenance] The [published-version replacement guidance](https://developers.openai.com/plugins/deploy/app-review#changing-published-metadata-versions-and-removing-the-plugin), retrieved by the automated monitor on October 12, 2026, says to keep the current version published while its replacement is reviewed, then publish the approved replacement directly. Publishing replaces the current version; removing it from publication first is unnecessary. Removing the published version without a replacement makes the plugin unavailable. This supersedes the earlier upstream instruction to remove the current version before publishing an approved replacement; human policy verification and actual-host acceptance remain pending.

[docs:desktop-only] The [desktop-only submission guide](https://developers.openai.com/plugins/deploy/desktop-only), retrieved by the automated monitor on October 15, 2026, documents local stdio MCP submissions for approved partners whose submitting organization has been allowlisted. The documented route is **Create plugin → Skills only → Upload ZIP**, with the local server configuration, server and dependencies included. This is a separate eligibility-gated path. The December 8 remote submission guide instead directs publishers to include the public HTTPS endpoint and authentication declaration in the ZIP before upload; it no longer prescribes the **With MCP** route. Route labels are documentation evidence, not a claim that every organization sees the same portal controls.

[docs:desktop-only] Skills-only plugins that require local execution declare `extensions.com.openai.requires_local_executor: true` in the root `plugin.json`, or the equivalent top-level field in the legacy `.codex-plugin/plugin.json`. Desktop-only plugins are installed through the ChatGPT desktop app and used in locally running threads. Confirm organization eligibility with OpenAI; the manifest flag does not establish submission access. Ritmo's current Streamable HTTP checks and draft package export do not launch stdio servers, produce a self-contained desktop plugin ZIP, or verify this path.

[docs:submission] The [submission guide](https://developers.openai.com/plugins/deploy/submission#connect-and-scan-your-mcp-server), captured on October 14, 2026, explicitly says the portal saves a draft while the form is completed. Filling fields or advancing a saving step therefore exceeds read-only inspection even before final submission. Read-only portal observations do not verify intermediate validation, reviewer-access fields or final attestations.

[implementation] `package` writes draft Markdown and JSON. When submission cases exist, it also writes a test suite: positive checks require the first listed tool, and negative checks forbid all calls. It does not copy media or skill bundles, verify written expected results, run tests, upload materials, or decide approval. Review the files and strengthen generated assertions before replay.

## 9. Portable MCP Apps and Claude review

[docs:apps] Use `_meta.ui` fields and the `ui/*` bridge for portability; do not depend on OpenAI-specific identity or `window.openai` methods in a portable-only UI.

[docs:claude] Connector review expects clear titles/descriptions, honest annotations, separated read/write actions, useful successful/error results, and appropriate public documentation/test access. Tool descriptions must not inject unrelated behavioral instructions. Ritmo implements selected metadata, UI and listing checks; it does not establish API ownership, directory eligibility, public-repository availability or full host functional quality.

## 10. Updating this contract

Before changing a rule, read its primary source, record the verification date and evidence category here, add a synthetic fixture, and update user-visible command documentation. Keep unknown negotiation, caching, portal and client-version behavior explicit. A changed source or a local passing check is not itself actual-host acceptance.

## Local simulator and validation behaviour

[implementation] The simulator uses a local source-fidelity prompt and current-turn URL/title diagnostic; these are toolkit heuristics, not host requirements or semantic verification. Token counts are provider-reported; limited estimates and the dated official pricing source are documented in [simulation](simulation.md).

[implementation] Summary guidance preserves claim direction, audience, conditions, exceptions, uncertainty and speaker attribution. Missing answers and untested populations remain unknown. This is a local prompt policy within the existing completion calls, not an automatic semantic verifier or a guarantee of model accuracy. Opt-in live evaluations use synthetic excerpts and recorded review rubrics; successful execution is not a semantic pass.

[implementation] §2/§8 portal observations about missing annotations, security schemes and output schemas apply to the ChatGPT profile. §9's MCP Apps/Claude directory profile does not inherit those presence requirements. Local listing configuration is reported as local evidence, not as an inspection of remote policy/support pages. Description-quality text matching is inferred guidance, not verified semantic completeness.
