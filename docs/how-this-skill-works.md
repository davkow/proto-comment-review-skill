# How `review-proto-comments` Works (For Beginners to Agent Skills)

If you are new to `SKILL.md` files, think of one as a **reusable checklist or playbook** saved inside a project (`.agent/skills/<skill-name>/SKILL.md`). Instead of typing a long prompt from scratch every time you ask an AI to review docs—and hoping it remembers your rules—you save the workflow once in `SKILL.md`, and any compatible AI assistant can follow the exact same steps and safety rules on demand.

---

## Why `review-proto-comments` Was Created

In API-first projects built with Protocol Buffers (`.proto` files), the `//` comments above services, RPCs, messages, and fields are **not internal notes for developers**—they are the **source text that gets compiled directly into published API reference websites and client-library docs** (Java, Python, Go, etc.).

Before this skill, teams had a gap between two imperfect options:

1. **Automated linters (like `api-linter`) check syntax and structure, not meaning.**
   They catch rule violations (such as missing `Deprecated:` tags), but they don't notice when a comment copied from another message references a field that doesn't exist, uses REST/JSON terminology (`items`) in a gRPC file (`buckets`), or wraps a field name across two lines so it renders broken on the published website (`metadata. owner`).
2. **Unassisted AI proofreading is risky.**
   Without strict instructions, an AI might "helpfully" rewrite code examples, fix intentional legacy strings, invent missing details (like server limits or headers it cannot see in the file), or drop `[TODO]` notes straight into `.proto` files.

`review-proto-comments` was created to **review `.proto` source text as published documentation**, combining schema cross-checking with strict safety boundaries.

---

## What the Skill Actually Does

When you point an agent at a `.proto` file or pull request using [`SKILL.md`](../.agent/skills/review-proto-comments/SKILL.md), it follows a repeatable 7-step playbook:

1. **Finds the target `.proto` files** (changed files in git or a folder you name) and checks imported API annotation files.
2. **Reads every documented element** (services, RPCs, messages, fields, `oneof`s, enums) alongside its actual proto definition and annotations (like `REQUIRED`, `OUTPUT_ONLY`, or `deprecated = true`).
3. **Checks comments against the real schema** to catch:
   - **Accuracy drift:** Comments naming fields that don't exist in the response message, or saying `Optional.` on a `REQUIRED` field.
   - **Rendering bugs:** Line breaks inside backticked field paths, unmatched quotes, or unfinished sentences ending in a dangling `:`.
   - **Style/AIP issues:** Misplaced `Deprecated:` notices or Markdown headings where the doc generator forbids them.
4. **Enforces "Blast Radius Guardrails"** so edits stay safe:
   - **Comment-only:** Never touches field numbers, types, names, or options.
   - **Don't touch what's already valid:** Skips clean comments and preserves literal examples (even intentional legacy typos inside quotes).
   - **Never guess:** If something can't be verified from the `.proto` file (like an undocumented auth header or backend size limit), it does **not** invent an answer or put `[TODO]` inside the `.proto` diff.
5. **Runs `api-linter` / `buf lint` / `protoc`** (when installed) so suggested edits stay valid.
6. **Outputs review suggestions + a structured Review Summary** with four clear buckets:
   - Clean, committable **comment-only diff suggestions**
   - **Accuracy issues** found
   - **Style & rendering issues** found
   - **Claims that could not be verified** (questions routed to the author instead of inside the `.proto` file)

---

## Why This Pattern Works Well for Repeatable Doc Tasks

For someone new to Agent Skills, this is the main takeaway: a `SKILL.md` turns a one-off prompt into a **predictable, testable tool**. Because the rules and guardrails are written down—and tested against both tricky fixtures ([`seeded-samples/`](../seeded-samples/)) and real Google API files ([`real-world-demo/`](../real-world-demo/))—different people on a team can run the skill on new `.proto` changes and get consistent, review-ready suggestions every time.
