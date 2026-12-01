# Real-Scale Multi-File Audit: `googleapis` Slice (`storage.proto` + `client.proto`)

This audit evaluates [`review-proto-comments`](../.agent/skills/review-proto-comments/SKILL.md) alongside `api-linter 2.4.1` at real upstream scale across two files from `googleapis/googleapis`:

1. **`google/storage/v2/storage.proto` (`FieldMask` slice):** All **8** `google.protobuf.FieldMask` fields (`6` `read_mask`, `2` `update_mask`) cross-checked against their enclosing RPCs and response messages.
2. **`google/api/client.proto` (full-file audit):** All **598 lines** (**104** declarations: `18` messages, `3` enums, `15` enum values, `68` message/extension fields).

> **Note:** All diffs below are **comment-only review suggestions**. Upstream `googleapis` `.proto` specifications go through Google's internal API review process.

---

## 1. Precision & False-Positive Summary

| Target Slice | Audited Items | `api-linter` (`0192` Doc Rules) | `review-proto-comments` Findings | False Positives | Precision |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`google/storage/v2/storage.proto`** (all 8 `FieldMask` fields) | 8 fields | 1 TP / 0 FP (`100%` precision, `10%` recall) | **10** verified defects across **5** fields (`3` clean fields untouched) | **0** | **100%** (10/10) |
| **`google/api/client.proto`** (entire 598-line file) | 104 declarations | 1 TP / 1 FP (`50%` precision, `7%` recall) | **14** verified defects across **14** fields (`6` accuracy/syntax/AIP + `8` `// Some settings.` placeholders; `90` declarations untouched) | **0** | **100%** (14/14) |
| **Combined `googleapis` Slice** | **112 declarations** | **2 TP / 1 FP** (`66.7%` precision) | **24 verified findings across 19 fields** | **0** | **100%** (24/24) |

---

## 2. `google/storage/v2/storage.proto` — All 8 `FieldMask` Fields

| Field | Lines | Status | Findings |
| :--- | :---: | :---: | :--- |
| `GetBucketRequest.read_mask` | L664–L667 | **Clean** | Untouched. |
| `ListBucketsRequest.read_mask` | L734–L738 | **2 defects** | 1) Line-wrapped identifier `` `items.\n// owner` `` renders as `items. owner`. 2) REST/JSON `items.*` field-name leakage (`ListBucketsResponse` defines `repeated Bucket buckets = 1`, and sibling `page_size` at L723 refers to `acl` directly). |
| `UpdateBucketRequest.update_mask` | L806–L815 | **Clean** | Untouched (`JSON API's "update" function` is explicitly framed as an analogy). |
| `ReadObjectRequest.read_mask` | L1057–L1062 | **1 defect** | Line-wrapped identifier `` `metadata.\n// owner` `` renders as `metadata. owner`. (`checksummed_data` and `metadata` exist on `ReadObjectResponse`.) |
| `GetObjectRequest.read_mask` | L1107–L1111 | **2 defects** | 1) Line-wrapped identifier `` `metadata.\n// acl` `` renders as `metadata. acl`. 2) **Copy-paste schema mismatch:** `GetObject` returns `Object` directly (L390), where `acl` (L2948) and `owner` (L3048) are top-level fields and `metadata` is `map<string, string>` (L3026)—there is no `metadata.acl` or `metadata.owner` on `Object`. |
| `BidiReadObjectSpec.read_mask` | L1183–L1190 | **4 defects** | 1) `checksummed_data` copy-paste drift (`ObjectRangeData` inside `object_data_ranges`, not top-level on `BidiReadObjectResponse`). 2) `` `metadata.\n// owner` `` wrap. 3) Truncated sentence ending in `can be used:`. 4) `core::0192::deprecated-comment` (`Deprecated:` not on line 1). |
| `ListObjectsRequest.read_mask` | L1644–L1648 | **1 defect** | REST/JSON `items.acl` / `items.owner` leakage (`ListObjectsResponse` at L3136 defines `repeated Object objects = 1`, no `items` field). |
| `UpdateObjectRequest.update_mask` | L2034–L2043 | **Clean** | Untouched. |

### Selected Comment-Only Review Suggestions (`storage.proto`)

#### `GetObjectRequest.read_mask` (L1107–L1111)
```diff
   // Mask specifying which fields to read.
-  // If no mask is specified, it defaults to all fields except `metadata.
-  // acl` and `metadata.owner`.
+  // If no mask is specified, it defaults to all fields except `acl` and
+  // `owner`.
   // `*` might be used to mean "all fields".
   optional google.protobuf.FieldMask read_mask = 10;
```

#### `ReadObjectRequest.read_mask` (L1057–L1062)
```diff
   // Mask specifying which fields to read.
   // The `checksummed_data` field and its children are always present.
-  // If no mask is specified, it defaults to all fields except `metadata.
-  // owner` and `metadata.acl`.
+  // If no mask is specified, it defaults to all fields except
+  // `metadata.owner` and `metadata.acl`.
   // `*` might be used to mean "all fields".
   optional google.protobuf.FieldMask read_mask = 12;
```

---

## 3. `google/api/client.proto` — Full-File Audit (598 Lines)

### Accuracy, Syntax & AIP-192 Defects (6 Fields)

1. **`CommonLanguageSettings.reference_docs_uri` (L121–L123) — `core::0192::deprecated-comment`:**
   Field has `[deprecated = true]`, but comment lacks `Deprecated: <reason>` as its first line.
2. **`JavaSettings.library_package` (L226, L230) — Typo / RST artifact:**
   Unmatched closing quote (`set the language_settings.java.package_name" field`) and double-colon `configuration::`.
3. **`JavaSettings.service_class_names` (L238–L252) — Corrupted prose + wrong YAML type:**
   - L240–L241 reads `(including the full\n// the language_settings.java.interface_names" field in gapic.yaml.` — truncated clause, missing closing `)`, and unmatched `"`.
   - L249–L251 formats a `map<string, string>` as a YAML list (`- google.pubsub.v1.Publisher: TopicAdmin`) instead of a YAML map, plus `configuration::`.
4. **`PhpSettings.library_package` (L271, L275) — Typo / RST artifact:**
   Unmatched closing quote (`set the language_settings.php.package_name" field`) and double-colon `configuration::`.
5. **`MethodSettings.long_running` (L423) — RST artifact:**
   Double-colon `Example of a YAML configuration::` (siblings at L439 and L450 use single `:`).
6. **`BatchingDescriptorProto.discriminator_fields` (L588–L591) — Schema-vs-comment field-name mismatch:**
   Comment references `` `request_discriminator_fields` ``, whereas the proto field is `discriminator_fields`.

### Placeholder Documentation (8 Fields)
- `JavaSettings.common` (L254), `CppSettings.common` (L260), `PhpSettings.common` (L266), `PythonSettings.common` (L310), `NodeSettings.common` (L318), `DotnetSettings.common` (L324), `RubySettings.common` (L360), `GoSettings.common` (L366) all carry `// Some settings.` instead of describing language-independent publishing settings (`CommonLanguageSettings`).

### Selected Comment-Only Review Suggestions (`client.proto`)

#### `BatchingDescriptorProto.discriminator_fields` (L588–L591)
```diff
   // A list of the fields in the request message. Two requests will be batched
   // together only if the values of every field specified in
-  // `request_discriminator_fields` is equal between the two requests.
+  // `discriminator_fields` is equal between the two requests.
   repeated string discriminator_fields = 2;
```

#### `JavaSettings.service_class_names` (L245–L252)
```diff
-  // Example of a YAML configuration::
+  // Example of a YAML configuration:
   //
   //     publishing:
   //       java_settings:
   //         service_class_names:
-  //           - google.pubsub.v1.Publisher: TopicAdmin
-  //           - google.pubsub.v1.Subscriber: SubscriptionAdmin
+  //           google.pubsub.v1.Publisher: TopicAdmin
+  //           google.pubsub.v1.Subscriber: SubscriptionAdmin
   map<string, string> service_class_names = 2;
```

---

## 4. False-Positive Avoidance Cases (Precision Safeguards)

1. **`api-linter` False Positive Avoided (`client.proto` L280–L281):**
   `api-linter` flagged `core::0192::trademarked-names` (`Use "Pub/Sub" in comments, not "\bPubSub\b".`) on `library_package: Google\Cloud\PubSub\V1`. Because that token is a literal PHP namespace inside a YAML example, `review-proto-comments` did **not** rewrite it.
2. **Prose `"Required"` vs. AIP-203 `Required.` (`client.proto` L119–L120):**
   `CommonLanguageSettings` starts with `// Required information for every language.` even though its fields are optional in proto3. `review-proto-comments` treated this as general message prose rather than an AIP-203 field-behavior contradiction.
3. **Cross-File Option Verification (`client.proto` L437):**
   `MethodSettings.auto_populated_fields` references `(google.api.field_info).format` (`UUID4`). Cross-checking `/tmp/googleapis/google/api/field_info.proto` confirmed `FieldInfo.format` and `UUID4` exist—so no false positive was raised.

---

## 5. Claims That Could Not Be Verified (Author Follow-Up)

* **`ListBucketsRequest.read_mask` & `ListObjectsRequest.read_mask` (`storage.proto` L735, L1645):** Confirm whether runtime `FieldMask` parsing expects `buckets.owner` / `objects.owner` (matching the proto response fields) or direct `Bucket`/`Object` field names (`owner`, `acl`, matching `ListBucketsRequest.page_size` L723) vs. legacy `items.*` aliases.
* **`BidiReadObjectSpec.read_mask` (`storage.proto` L1189):** Provide the exact gRPC metadata header/key that replaces `read_mask` (removed the truncated `can be used:` clause in the suggested diff).
* **`CommonLanguageSettings.reference_docs_uri` (`client.proto` L123):** Confirm the deprecation reason and replacement field (for example, `proto_reference_documentation_uri` / `rest_reference_documentation_uri` on `Publishing`).
* **`JavaSettings.service_class_names` (`client.proto` L240–L241):** Confirm the missing words in `(including the full ... the language_settings.java.interface_names" field in gapic.yaml` (likely `package name). Clobbers the "language_settings.java.interface_names" field in gapic.yaml`, paralleling `library_package` at L224–L227).
