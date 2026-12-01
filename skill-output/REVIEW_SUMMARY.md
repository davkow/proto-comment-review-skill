# Review Summary (`clean-samples/*.proto`)

Structured output from running [`review-proto-comments`](../.agent/skills/review-proto-comments/SKILL.md) and `api-linter 2.4.1` on `clean-samples/`.

## Review Suggestions (Comments Changed)

- **`tunnel_service.proto`**
  - `CreateTunnelRequest.tunnel_id`: Updated comment prefix from `Optional.` to `Required.` to match `[(google.api.field_behavior) = REQUIRED]`.
  - `GetTunnelStatusRequest.read_mask`: Removed inaccurate claim referencing non-existent `tunnel_metrics`.
  - `ListTunnelsRequest.read_mask`: Replaced REST/JSON `items.preshared_key` with `tunnels.preshared_key` to match `ListTunnelsResponse.tunnels`.
- **`log_streaming.proto`**
  - `LogStreamingService`: Removed `// ## External SIEM Log Streaming` heading (`core::0192::no-markdown-headings`).
  - `LogStreamSpec.webhook_url`: Removed truncated `// Supported authentication headers:` line.
  - `LogStreamSpec.filter_expression`: Moved `// Deprecated: Use \`structured_filter\` instead.` to line 1 (`core::0192::deprecated-comment`).
  - `LogStreamSpec.read_mask`: Removed broken line-wrapped `sink.\n// credentials` exclusion claim.
- **`bgp_status_trap.proto`**
  - No changes (`diff -u` = 0). Preserved `"Recieved ACK from peer; keepalive timer active for it."`, valid first-line `Deprecated:` comment, and all annotations.

## Accuracy Issues Found

- **`CreateTunnelRequest.tunnel_id` (`tunnel_service.proto`):** Comment said `Optional.` while annotated `[(google.api.field_behavior) = REQUIRED]`.
- **`GetTunnelStatusRequest.read_mask` (`tunnel_service.proto`):** Referenced `tunnel_metrics`, which does not exist on `TunnelStatusResponse` (it defines `TunnelHealth tunnel_health = 1`).
- **`ListTunnelsRequest.read_mask` (`tunnel_service.proto`):** Referenced `items.preshared_key`, whereas `ListTunnelsResponse` defines `repeated Tunnel tunnels = 1`.
- **`LogStreamSpec.read_mask` (`log_streaming.proto`):** Referenced `sink.credentials`, though `LogStreamSpec` has no `sink` field.

## Style & Rendering Issues Found

- **`LogStreamingService` (`log_streaming.proto`):** Contained Markdown heading `## External SIEM Log Streaming` (`api-linter` `core::0192::no-markdown-headings`).
- **`LogStreamSpec.filter_expression` (`log_streaming.proto`):** Placed `Deprecated: ...` on line 2 instead of line 1 (`api-linter` `core::0192::deprecated-comment`).
- **`LogStreamSpec.read_mask` (`log_streaming.proto`):** Split `` `sink.\n// credentials` `` across lines, breaking generated identifier rendering.
- **`LogStreamSpec.webhook_url` (`log_streaming.proto`):** Ended with an unfinished dangling colon (`Supported authentication headers:`).

## Claims That Could Not Be Verified (Author Follow-Up)

- **`Tunnel.mtu_bytes` (`tunnel_service.proto`):** Confirm whether backend enforcement actually enforces the `576`–`1400` byte range (`mtu_bytes` has no validation option in `.proto`).
- **`GetTunnelStatusRequest.read_mask` (`tunnel_service.proto`):** Confirm whether `tunnel_health` (previously written as `tunnel_metrics`) should be documented as always present regardless of mask.
- **`ListTunnelsRequest.read_mask` (`tunnel_service.proto`):** Confirm whether `FieldMask` paths are rooted at `ListTunnelsResponse` (`tunnels.preshared_key`) or `Tunnel` (`preshared_key`).
- **`LogStreamSpec.webhook_url` (`log_streaming.proto`):** Provide the supported authentication headers if applicable (removed the dangling prompt from the `.proto` comment).
- **`LogStreamSpec.read_mask` (`log_streaming.proto`):** Confirm whether any `LogStreamSpec` fields are excluded by default when `read_mask` is omitted (removed non-existent `sink.credentials`).
