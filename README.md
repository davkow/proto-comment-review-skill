# Review Proto Comments (`SKILL.md`)

An open-standard agent Skill ([agentskills.io](https://agentskills.io)) that audits Protocol Buffer (`.proto`) source documentation—the single-source specification text compiled into published API reference pages and generated client-library docstrings—and produces comment-only **review suggestions** without altering schema definitions or unverified runtime claims.

## Why this Skill exists
Automated proto linters (such as `api-linter` and `buf lint`) check wire safety and structural AIP rules, while generic text proofreaders miss contract drift between comments, annotations, and generated SDK docs:
1. **Schema-vs-comment drift:** Copy-pasted comments reference fields from sibling RPCs (`tunnel_metrics` instead of `tunnel_health`, or `ReadObjectResponse.checksummed_data` inside `BidiReadObjectSpec`) or leak REST/JSON names (`items.*`) into gRPC messages.
2. **Annotation contradictions:** Comment prefixes (`Optional.`) contradict `google.api.field_behavior` options (`REQUIRED`, `OUTPUT_ONLY`), or deprecation notices miss AIP-192's required first-line `Deprecated: <reason>` placement.
3. **Generated-doc rendering traps:** Backticked field paths split across lines (`metadata.\n// owner`) render as broken identifiers (`metadata. owner`) on published Java/Python/Go reference pages, and truncated sentences leave dangling colons (`can be used:`).
4. **Unverified runtime claims:** Comments often assert server-side limits, default exclusions, or header names that cannot be proven from the `.proto` AST—naive edits either invent fake details or silently delete useful context.

## Skill architecture
The complete skill definition is located at [`.agent/skills/review-proto-comments/SKILL.md`](.agent/skills/review-proto-comments/SKILL.md).

It pairs schema cross-checking, AIP-192/203 alignment, and `api-linter` validation with strict **Blast Radius Guardrails** so the agent outputs **review suggestions** only—never modifying field numbers, types, `google.api.*` options, or deliberate legacy strings inside examples, and always separating unverified claims from verified defects.

## Evaluation methodology (Baseline vs. Skill)
To validate the skill objectively, I built a controlled 3-file `.proto` test suite (`seeded-samples/`) alongside a multi-file real-world `googleapis` slice (`real-world-demo/`), verifying all outputs with `api-linter 2.4.1`:

1. **Seeded test harness (`seeded-samples/`):** Created two flawed CloudBridge `.proto` services plus one control file (`bgp_status_trap.proto`) containing intentional traps (a deliberate legacy firmware typo `"Recieved"` and pronoun `"it"` inside a quoted output example, plus a valid `Deprecated:` first-line comment).
2. **Baseline run (`baseline/`):** Asked an unassisted agent (no skill loaded) to audit `clean-samples/` with answer-key comments stripped.
3. **Skill + linter run (`skill-output/` & `real-world-demo/`):** Ran `review-proto-comments` paired with `api-linter 2.4.1` on `clean-samples/`, and ran a multi-file `googleapis` slice audit (`112` declarations across all `8` `FieldMask` fields in `google/storage/v2/storage.proto` plus all `598` lines of `google/api/client.proto`) in [`real-world-demo/googleapis-slice-audit.md`](real-world-demo/googleapis-slice-audit.md).

### Verified results

| Test case | Baseline (No Skill) | `api-linter` Alone | `review-proto-comments` (+ `api-linter`) |
| :--- | :--- | :--- | :--- |
| **`tunnel_service.proto`** (`REQUIRED`/`Optional.` conflict, `tunnel_metrics` drift, `items.*` leakage, `mtu_bytes` unverified bounds) | **Partial Fail:** Fixed `REQUIRED` conflict, but silently deleted `tunnel_metrics` check and assumed `tunnels.preshared_key` without flagging unverified `FieldMask` root. | **0 Doc Findings:** Caught zero of the 4 comment accuracy/drift issues (`0192`/`0203` = 0). | **Pass:** Fixed `REQUIRED` mismatch and `items.` drift cleanly; routed unverified `tunnel_health`, `FieldMask` root, and `mtu_bytes` bounds to `REVIEW_SUMMARY.md`. |
| **`log_streaming.proto`** (Markdown heading, `Deprecated:` placement, `sink.\n// credentials` wrap, dangling `:`) | **Partial Fail:** Removed heading and dangling colon, but **missed `core::0192::deprecated-comment`** (`Deprecated:` stayed on line 2). | **Partial (`2` hits):** Flagged `0192::no-markdown-headings` and `0192::deprecated-comment`, missed broken wrap & dangling colon. | **Pass (`0` `0192`/`0203` hits):** Fixed heading, moved `Deprecated:` to line 1, removed unverified `sink.credentials`/dangling prompt and logged both in `REVIEW_SUMMARY.md`. |
| **`bgp_status_trap.proto`** (Control file & `"Recieved"` legacy firmware string trap) | **Pass (`diff -u` = 0):** Preserved `"Recieved"` and schema. | **0 Doc Findings:** No `0192`/`0203` errors. | **Byte-for-Byte Identical (`diff -u` = 0):** Zero false positives; preserved `"Recieved"`, `"it"`, and valid `Deprecated:` notice. |
| **`google/storage/v2/storage.proto`** (Real slice: all `8` `FieldMask` fields) | — | **1 TP / 0 FP (`10%` recall):** Caught `0192::deprecated-comment` (L1190); missed `GetObjectRequest` `metadata.acl` drift, `items.*` leaks, and line wraps. | **10 TP / 0 FP (`100%` precision):** Flagged all `10` defects across `5` fields (`GetObjectRequest`, `BidiReadObjectSpec`, `ListBuckets`, `ListObjects`, `ReadObject`); left `3` clean masks untouched. |
| **`google/api/client.proto`** (Full file: `598` lines, `104` declarations) | — | **1 TP / 1 FP (`50%` precision):** Caught `0192::deprecated-comment` (L123); falsely flagged `Google\Cloud\PubSub\V1` PHP namespace (L281). | **14 TP / 0 FP (`100%` precision):** Caught `request_discriminator_fields` mismatch, corrupted `service_class_names` prose/YAML, `reference_docs_uri`, `8` `// Some settings.` placeholders; avoided `PubSub` FP. |

### Sample before-and-after transformation (`google/storage/v2/storage.proto`)
On `BidiReadObjectSpec.read_mask` (L1183–L1190), the `.proto` comment compiles verbatim onto the published Java reference page (`com.google.storage.v2.BidiReadObjectSpec#getReadMask()`), propagating `metadata. owner` and the dangling colon (`can be used:`):

**Before (`google/storage/v2/storage.proto`, L1183–L1190):**
```protobuf
  // Mask specifying which fields to read.
  // The `checksummed_data` field and its children are always present.
  // If no mask is specified, it defaults to all fields except `metadata.
  // owner` and `metadata.acl`.
  // `*` might be used to mean "all fields".
  // As per https://google.aip.dev/161, this field is deprecated.
  // As an alternative, `grpc metadata` can be used:
  optional google.protobuf.FieldMask read_mask = 12 [deprecated = true];
```

**After (`real-world-demo/storage-v2-demo.md` — Clean Comment-Only Review Suggestion):**
```protobuf
  // Deprecated: As per https://google.aip.dev/161, this field is deprecated.
  // Mask specifying which fields to read.
  // The `object_data_ranges.checksummed_data` field and its children are
  // always present.
  // If no mask is specified, it defaults to all fields except
  // `metadata.owner` and `metadata.acl`.
  // `*` might be used to mean "all fields".
  optional google.protobuf.FieldMask read_mask = 12 [deprecated = true];
```

*(The missing replacement gRPC metadata header from `can be used:` is flagged in the Review Summary under **Claims That Could Not Be Verified (Author Follow-Up)** rather than injected into the `.proto` diff.)*

## How to use this skill
Copy the `.agent/skills/review-proto-comments/` folder into any workspace using an `agentskills.io`-compatible agent (such as Antigravity IDE, Claude Code, or Gemini CLI) and prompt:

> *"Use the `review-proto-comments` skill to audit the `.proto` files in `[folder]` and output comment-only review suggestions."*

*(Note: For upstream repositories such as `googleapis`, treat outputs as **review suggestions**—changes to published API specifications still go through the repository's own API review process.)*
