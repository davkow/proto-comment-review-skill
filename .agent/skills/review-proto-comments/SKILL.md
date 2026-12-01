---
name: review-proto-comments
description: >-
  Reviews and generates comment-only improvement suggestions for Protocol Buffer
  (.proto) source documentation that feeds published API reference docs and
  generated client-library docstrings. Use when auditing changed or target
  .proto files for technical accuracy, annotation alignment, completeness, and
  documentation style compliance.
---

# Protocol Buffer Documentation Reviewer (`review-proto-comments`)

## Purpose
In API-first ecosystems (such as Google APIs), `.proto` comments are **not internal code notes**—they are the single-source specification text compiled directly into published API reference pages and generated client-library docstrings (Java, Go, Python, C++, etc.).

This skill audits `.proto` documentation comments against the surrounding schema, annotations, and documentation style rules, and produces **comment-only review suggestions** (since upstream repositories such as `googleapis` enforce their own formal API review process).

## Workflow

1. **Identify Target `.proto` Files:**
   * Inspect changed `.proto` files (`git diff --name-only` / `git status`) or the explicit `.proto` file paths requested by the user.
   * Load imported API-definition protos when present locally (for example, `google/api/field_behavior.proto`, `google/api/client.proto`, `google/api/resource.proto`).

2. **Extract Documentation Comments by Declaration:**
   * Extract leading/detached `//` (and `/* ... */`) comments attached to every:
     * `service` and `rpc`
     * `message` and nested `message`
     * `field` and `oneof`
     * `enum` and `enum` value

3. **Cross-Check Comments Against Schema & Design Contracts:**
   * **Proto Definitions:** Verify every referenced field name, message name, RPC name, and type actually exists on the referenced message/response (catch copy-paste drift from sibling RPCs or REST/JSON field-name leakage).
   * **Field Behavior Annotations:** Compare comment prefixes and prose against `google.api.field_behavior` (`REQUIRED`, `OPTIONAL`, `OUTPUT_ONLY`, `IMMUTABLE`) and `proto3` `optional` / `deprecated = true` options.
   * **API Design & Sibling Consistency:** Check alignment with `google.api.resource_reference`, `google.api.method_signature`, and project/AIP documentation rules (such as AIP-192 documentation style and AIP-203 field behavior prefixes).
   * **Related Source Docs:** When a related doc or reference file is available, verify claims match without contradicting published behavior.

4. **Check for Documentation Defects:**
   * **Inaccurate Behavior Descriptions:** Statements contradicting message types, response structures, or options.
   * **Missing Parameter/Field Details:** Missing units, valid value sets, format patterns, default behavior, or deprecation replacements.
   * **Terminology Inconsistencies:** Mixing REST/JSON terms (e.g., "query parameter", `items`) with gRPC/proto symbols, or inconsistent naming across sibling fields.
   * **Obsolete or Incomplete Statements:** Dangling colons, unfinished sentences, or stale migration notes.
   * **Doc-Generator Rendering Traps:** Line wraps inside backticked identifiers (e.g., `` `metadata.\n// owner` `` rendering as `metadata. owner`), unescaped markdown, or broken cross-reference links (`[Name][full.proto.Symbol]`).

5. **Draft Comment-Only Review Suggestions:**
   * Apply the repository's documentation style guide (or AIP-192 conventions if none is specified).
   * **Strict Blast Radius Guardrails:**
     * **DO NOT** modify field numbers, field names, types, `oneof` layouts, `option` values, or `google.api.*` annotations.
     * **DO NOT** invent unverified server-side behaviors, header names, quotas, or IAM permissions to fill gaps—flag them as unverified instead.
     * **DO NOT** inject inline placeholders such as `[AUTHOR ACTION REQUIRED: ...]` or `[TODO: ...]` into the `.proto` comment diff itself. Keep suggested `.proto` comments clean and directly committable for verified fixes, and route all unverified gaps or author questions to the **Review Summary** (or PR review comment).
     * **DO NOT** rewrite comments that are already accurate, complete, and compliant.
     * Frame all edits as **review suggestions** (diff/patch proposals) unless the user explicitly asks to write them to disk.

6. **Run Available Validation:**
   * Run protobuf and documentation linters if installed in the workspace (`buf lint`, `api-linter`, `protoc`) to confirm suggested comment edits remain syntactically valid and pass doc-lint checks.
   * If those tools are unavailable in the environment, state explicitly which checks were not run.

7. **Produce Structured Review Summary:**
   Report findings and unverified author-action questions in four explicit sections (never inside `.proto` comment lines):
   * **Review Suggestions (Comments Changed):** File, symbol, line range, and clean, committable before/after diff.
   * **Accuracy Issues Found:** Schema-vs-comment mismatches, annotation contradictions, or copy-paste drift.
   * **Style & Rendering Issues Found:** Formatting, line-wrap breaks, terminology drift, or incomplete sentences.
   * **Claims That Could Not Be Verified (Author Follow-Up):** Runtime behaviors, external headers/alternatives, default exclusions, or server-enforced limits not provable from the `.proto` source.
