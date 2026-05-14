## Context

The current URDF-to-MJCF converter is a staged pipeline split across `make_mjcf_from_robot_description.py` and `urdf_to_mujoco_utils.py`. It assumes a single effective `mujoco_inputs` container, strips URDF collision meshes before conversion, derives MJCF collision geometry from visual-mesh processing, and supports a small set of converter-aware `processed_inputs` tags.

Several invalid or ambiguous authoring cases are not surfaced clearly today. Some inputs already fail explicitly, such as duplicate `raw_inputs` or `processed_inputs` inside a selected `mujoco_inputs` block, while other cases fall through silently, such as multiple sibling `mujoco_inputs` blocks or repeated processed entries that overwrite by dictionary key. This change is intended to improve robustness and authoring feedback without changing the conversion semantics for currently valid inputs.

The change also needs to create space for a later design that may distinguish visual-mesh and collision-mesh pipelines. That future direction is important, but the contract is not ready to freeze in this change.

## Goals / Non-Goals

**Goals:**

- Make the accepted converter input contract explicit and testable.
- Replace silent fallback in ambiguous converter input with actionable warnings or errors.
- Preserve the generated MJCF semantics for currently valid inputs.
- Define where stricter validation belongs in the parsing and post-processing stages.
- Record a forward-looking design direction for future visual/collision mesh separation without committing to a final requirement set yet.

**Non-Goals:**

- Changing the current visual-authoritative conversion pipeline for valid input.
- Freezing a long-term contract for separate visual and collision mesh processing.
- Expanding `processed_inputs` into a generic plugin or schema-extension mechanism in this change.
- Reworking mesh conversion, decomposition backends, or runtime simulation behavior.

## Decisions

### Treat converter robustness as a contract problem first

The first step will be to specify and validate the current authoring contract rather than broadening the converter surface immediately.

Rationale:

- The largest current risks come from ambiguity, not from missing conversion features.
- A documented and enforced contract creates a stable base for later extension work.
- This keeps the follow-up implementable with small code changes and strong regression coverage.

Alternative considered:

- Jump directly to supporting multiple `mujoco_inputs` blocks and dual mesh-source handling.
- Rejected for now because the merge rules, precedence rules, and repeated-entry semantics are not settled.

### Preserve current semantics for valid input and tighten invalid-input handling

The converter will keep the current pipeline for valid authoring patterns, but ambiguous or unsupported structures should no longer degrade silently.

Rationale:

- This matches the desired direction: no core semantic change, but more robust feedback.
- It avoids destabilizing current demos and users while still improving correctness at the authoring boundary.

Alternative considered:

- Leave existing silent fallback behavior in place and document it only.
- Rejected because documentation alone would preserve failure-prone ambiguity.

### Specify one effective `mujoco_inputs` block for now

The contract for this change will be that multiple top-level `mujoco_inputs` blocks are invalid. Future support for multiple blocks remains a design direction, not a requirement in this change.

Rationale:

- The current parser already behaves as if one block is authoritative, but does so implicitly.
- Declaring multiple blocks invalid is a conservative clarification that avoids inventing precedence rules prematurely.
- This leaves room for a later additive design that composes blocks safely.

Alternative considered:

- Define first-block-wins as the stable contract.
- Rejected because it would formalize an accidental parser behavior.

### Keep future visual/collision mesh separation in design, not spec

This change will document the current collision-stripping convention and preserve it. The design will note a future direction where visual meshes may stay on the `obj2mjcf` path while collision meshes may use a distinct CoACD-oriented path, but it will not define normative behavior yet.

Rationale:

- The user explicitly does not want that contract frozen yet.
- There are unresolved questions about precedence, author intent, and how mixed-source meshes should be validated.

Alternative considered:

- Introduce provisional requirements for dual mesh-source support now.
- Rejected because that would prematurely lock the architecture.

### Favor explicit validation stages over scattered implicit assumptions

Validation should be concentrated near parse and normalization boundaries:

- `parse_inputs_xml()` for container structure
- `get_processed_mujoco_inputs()` for processed-tag structure and repeated-entry checks
- post-processing integration points for unresolved site or target references

Rationale:

- These are the narrowest points where ambiguity is visible before it mutates into later-stage failures.
- This aligns diagnostics with author intent rather than with downstream MuJoCo parse failures.

## Risks / Trade-offs

- [Stricter validation may reject files that previously “worked by accident”] → Mitigation: preserve valid-input semantics, add targeted docs, and make error messages actionable.
- [Warnings vs errors may be hard to classify consistently] → Mitigation: define explicit categories in the implementation tasks and cover them with regression tests.
- [Documenting the current collision-stripping contract may be mistaken for endorsing it long-term] → Mitigation: separate “current contract” from “future design direction” in docs and design.
- [Future multiple-block support may conflict with the newly documented invalid state] → Mitigation: frame the invalid rule as the current contract and reserve multi-block composition for a later additive capability.

## Migration Plan

There is no deployment migration in the runtime sense. The implementation should roll out in this order:

1. Add contract and design documentation.
2. Add regression tests that capture current valid behavior and currently ambiguous cases.
3. Tighten parser and processed-input validation.
4. Update author-facing docs and error examples.

If stricter validation proves too disruptive, rollback is straightforward: remove or downgrade the new checks while keeping the added tests and documentation as guidance.

## Open Questions

- Which ambiguous inputs should be hard errors versus warnings?
- Should repeated processed entries be invalid uniformly, or should some categories allow merge semantics later?
- How should future multi-block support express ordering and precedence?
- For future dual mesh-source handling, should visual and collision sources be declared in separate processed tags, or should they be inferred from URDF structure plus policy flags?
