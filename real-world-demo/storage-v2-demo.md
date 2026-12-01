# Real-World Demo: `google/storage/v2/storage.proto` (`googleapis`)

This demo shows an end-to-end `review-proto-comments` audit on a real upstream Google API specification (`google/storage/v2/storage.proto` from `googleapis/googleapis`), paired with `api-linter 2.4.1` and the published Java client-library reference page.

> **Note:** Output below is framed strictly as **review suggestions**. Upstream `googleapis` `.proto` specifications go through Google's internal API review and approval process.

---

## 1. Source Text in `.proto` (`google/storage/v2/storage.proto`, L1183–L1190)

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

## 2. Published Text on the Java Reference Page

From `https://cloud.google.com/java/docs/reference/google-cloud-storage/latest/com.google.storage.v2.BidiReadObjectSpec` under `getReadMask()`:

> `Mask specifying which fields to read. The checksummed_data field and its children are always present. If no mask is specified, it defaults to all fields except metadata. owner and metadata.acl . * might be used to mean "all fields". As per https://google.aip.dev/161 , this field is deprecated. As an alternative, grpc metadata can be used:`

Every comment flaw in `storage.proto` compiles directly into the published SDK documentation: `metadata. owner` renders with a stray space, and the description ends with a dangling colon (`can be used:`).

---

## 3. Automated Validation (`api-linter 2.4.1`)

Running `api-linter -I /tmp/googleapis google/storage/v2/storage.proto` flags **103** total AIP issues, including **2 documentation (`core::0192::*`) violations**:

1. **Line 1190 (`BidiReadObjectSpec.read_mask`) — `core::0192::deprecated-comment`:**
   `Use "Deprecated: <reason>" as the first line in the comment.`
2. **Line 67 (`service Storage`, comment at L41) — `core::0192::no-markdown-headings`:**
   `Comments should not include Markdown headings.` (`// ## API Overview and Naming Syntax`)

---

## 4. `review-proto-comments` Findings & Review Suggestions

### Accuracy Issues Found
* **Schema-vs-comment copy-paste drift (`checksummed_data`):** The comment claims *"The `checksummed_data` field and its children are always present."* That wording was copied from `ReadObjectRequest.read_mask` (L1058), whose response (`ReadObjectResponse`, L1127) has a top-level `ChecksummedData checksummed_data = 1` field. In `BidiReadObjectResponse` (L1222–L1241), there is no top-level `checksummed_data` field; data chunks are returned in `repeated ObjectRangeData object_data_ranges = 6`, and `checksummed_data` is a child field of `ObjectRangeData` (L1324).

### Style & Rendering Issues Found
* **Broken backticked path across line wrap:** `` `metadata.\n// owner` `` splits a field path across lines, causing generated Javadoc to render `metadata. owner`.
* **Truncated sentence / dangling colon:** `As an alternative, `grpc metadata` can be used:` ends with `:` and omits the replacement metadata header or syntax.
* **AIP-192 deprecated comment position (`core::0192::deprecated-comment`):** The deprecation notice appears near the bottom of the comment instead of starting on the first line with `Deprecated: <reason>`.

### Claims That Could Not Be Verified (Author Follow-Up)
* **Exact gRPC metadata replacement header/key:** `storage.proto` does not specify which gRPC metadata header or key replaces `BidiReadObjectSpec.read_mask` (following the truncated `As an alternative, grpc metadata can be used:` line). Rather than guessing a header name or injecting a `[TODO]` into the `.proto` file, the skill strips the incomplete sentence in the suggested diff and flags this for the API owner in the Review Summary.
* **Default `FieldMask` exclusions:** Whether runtime enforcement excludes `metadata.owner` and `metadata.acl` by default cannot be verified from the `.proto` file alone.

### Suggested Comment-Only Diff
```diff
+  // Deprecated: As per https://google.aip.dev/161, this field is deprecated.
   // Mask specifying which fields to read.
-  // The `checksummed_data` field and its children are always present.
-  // If no mask is specified, it defaults to all fields except `metadata.
-  // owner` and `metadata.acl`.
+  // The `object_data_ranges.checksummed_data` field and its children are
+  // always present.
+  // If no mask is specified, it defaults to all fields except
+  // `metadata.owner` and `metadata.acl`.
   // `*` might be used to mean "all fields".
-  // As per https://google.aip.dev/161, this field is deprecated.
-  // As an alternative, `grpc metadata` can be used:
   optional google.protobuf.FieldMask read_mask = 12 [deprecated = true];
```
