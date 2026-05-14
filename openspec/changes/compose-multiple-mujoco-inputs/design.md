## Context

The URDF-to-MJCF converter currently assumes one effective `mujoco_inputs` container. The completed robustness follow-up intentionally rejected multiple top-level blocks because merge and precedence rules were not defined. That was the right interim contract, but modular URDF/xacro authoring benefits from letting independent modules contribute MuJoCo-specific inputs without forcing all content through one central block.

The existing documentation already separates the input surface into three authoring categories:

- `processed_inputs` for converter-aware directives such as mesh decomposition, cameras, lidar, and targeted element modification.
- `scene` for scene-level MJCF fragments such as assets, worldbody additions, visual settings, and gravity.
- `raw_inputs` as a minimal escape hatch for MJCF fragments copied verbatim into the generated MJCF.

Composition should reinforce that split instead of making `raw_inputs` the primary extension mechanism.

## Goals / Non-Goals

**Goals:**

- Support multiple top-level `mujoco_inputs` blocks in one selected URDF source while preserving standalone `mujoco_inputs` XML as a single-container source.
- Normalize multiple blocks into one effective input model before existing conversion stages consume it.
- Compose `processed_inputs` by appending entries and applying the existing conflict checks.
- Compose `scene` entries in document order without using first-block-wins behavior.
- Handle `raw_inputs` conservatively so invalid or ambiguous MJCF composition fails early with actionable errors.
- Preserve current valid single-block behavior.

**Non-Goals:**

- Deep-merging arbitrary MJCF XML.
- Inventing implicit precedence rules such as last-block-wins or first-block-wins.
- Expanding `processed_inputs` with new converter directives.
- Changing mesh-source behavior, collision-stripping behavior, or runtime simulation behavior.
- Validating every possible MuJoCo semantic conflict inside arbitrary raw MJCF.

## Decisions

### Normalize first, then reuse existing processing

Multiple `mujoco_inputs` blocks should be parsed into one effective container before downstream conversion steps receive `raw_inputs`, `processed_inputs`, or `scene` data.

Rationale:

- The current converter already has clear downstream stages for raw insertion, processed-input normalization, and scene extraction.
- A normalization boundary keeps composition rules centralized and testable.
- This avoids teaching every downstream stage about multiple source blocks.

Alternative considered:

- Let each downstream function iterate over multiple blocks.
- Rejected because it would scatter ordering and conflict behavior across the converter.

### Compose in document order

Blocks should be processed in the same order they appear under the selected root.

Rationale:

- Document order is visible to authors and stable after xacro expansion.
- It avoids hidden precedence configuration while still giving deterministic output.
- It matches XML authoring intuition better than arbitrary sorting.

Alternative considered:

- Add priorities or names to `mujoco_inputs` blocks.
- Rejected for this change because it adds a new authoring API before the basic composition contract is established.

### Append processed inputs and keep existing keyed conflict checks

All `processed_inputs` children should be appended into one effective processed-input list, then normalized through the existing processed-input validation rules. Repeated current uniqueness keys remain invalid, including duplicate `decompose_mesh mesh_name`, duplicate `camera site`, duplicate `lidar ref_site`, and duplicate `modify_element type/name`.

Rationale:

- `processed_inputs` expresses converter intent and already has category-specific keys.
- Existing conflict checks are the right safety boundary.
- This preserves the current recommendation to prefer processed inputs for converter-aware behavior.

Alternative considered:

- Let later blocks override earlier processed entries.
- Rejected because override semantics hide authoring mistakes and can silently change generated MJCF.

### Compose scene content separately from raw inputs

`scene` children should be collected from all blocks and appended in document order into one effective scene input.

Rationale:

- Scene data is already documented separately from `raw_inputs`.
- This avoids the current asymmetry where scene parsing can select the first block while raw/processed parsing rejects multiples.
- Scene composition should not depend on arbitrary first-block selection.

Alternative considered:

- Require scene content to live in only one block.
- Rejected because scene fragments are a common modular contribution point for lights, assets, and visual settings.

### Validate global singleton sections across injected scene and raw content

Some MJCF tags are global policy sections no matter whether authors place them under `scene` or `raw_inputs`. The current documentation shows gravity as an `option` under `scene`, while existing examples also place integrator configuration in `raw_inputs`. Composition should therefore validate singleton sections against the effective injected root content, not only within each sub-block type.

Rationale:

- Authors should not be able to accidentally produce two conflicting root-level `option` tags by splitting content across `scene` and `raw_inputs`.
- This aligns diagnostics with the generated MJCF shape rather than the author's source grouping.
- It preserves the recommendation that scene/world setup belongs in `scene` while still allowing raw inputs to serve as an escape hatch.

Alternative considered:

- Validate raw and scene content independently.
- Rejected because it misses cross-category conflicts that will still break or confuse the final MJCF.

### Keep raw-input composition shallow and conservative

`raw_inputs` should support shallow section merging for known appendable top-level MJCF sections, but should reject ambiguous singleton or deep-merge cases early.

Suggested categories:

- Appendable sections: `actuator`, `sensor`, `tendon`, `equality`, and `contact`. Merge child elements into one effective section in document order. When child elements have names or other clear uniqueness keys, conflicting duplicates should be rejected rather than overwritten.
- Singleton or policy sections: `option` and other global policy-like elements. Accept at most one non-empty effective definition across injected `scene` and `raw_inputs` content. If repeated definitions are identical, the converter may collapse them to one; if they differ, it must error.
- Ambiguous complex sections: `default` and unknown raw sections. Do not deep-merge by default. Reject repeated sections unless they are byte-equivalent or otherwise proven identical by a documented comparison.

Rationale:

- `raw_inputs` is documented as copied verbatim and should stay minimal.
- Shallow merging handles the common modular cases without pretending to understand all MJCF semantics.
- Failing early gives authors a clear fix: move shared global settings into a common block, use `scene` for scene-level content, or use `processed_inputs` when converter intent is available.

Alternative considered:

- Blindly append all raw XML fragments.
- Rejected because it can produce invalid MJCF or confusing MuJoCo parser failures for duplicate `option`, conflicting `default` classes, or repeated named elements.

Alternative considered:

- Fully validate and deep-merge MJCF.
- Rejected because that would duplicate MuJoCo schema semantics and expand the converter beyond its current responsibility.

## Risks / Trade-offs

- [Some multi-block raw inputs will still be rejected] -> Mitigation: this is intentional; docs should recommend `processed_inputs` and `scene` first and explain how to consolidate global raw settings.
- [Shallow raw-input rules may not cover every valid MJCF composition] -> Mitigation: start with a small documented safe set and expand only with tests.
- [Document order can still surprise authors after xacro expansion] -> Mitigation: diagnostics should reference the normalized block order or source index where possible.
- [Identical-fragment comparison can be fragile if based on raw text] -> Mitigation: compare normalized element structure where practical, or choose the stricter rule of rejecting repeated singleton sections unless the implementation can prove identity reliably.
- [This changes a previously invalid input shape into a valid one] -> Mitigation: preserve single-block behavior and require explicit regression coverage for multi-block cases.

## Migration Plan

1. Add parser normalization for multiple top-level `mujoco_inputs` blocks while preserving the existing single-block path.
2. Route both raw/processed parsing and scene parsing through the same normalized effective container.
3. Add processed-input composition tests that verify non-conflicting entries merge and conflicting keys fail.
4. Add raw-input composition tests for appendable sections, singleton conflicts, repeated `default`, and unknown repeated sections.
5. Update `tools.rst` to replace the current single-block invalid rule with the new composition contract and authoring recommendations.

Rollback is straightforward: restore the current single-block rejection rule and keep the documentation/tests aligned with whichever contract is active.

## Open Questions

- Should repeated identical singleton raw sections be accepted, or should all repeated singleton sections be rejected for simpler diagnostics?
- Which raw section child keys should be treated as uniqueness keys in the initial implementation?
- Should the converter report source line numbers when XML parser support makes that practical, or is block index/tag path sufficient for the first version?
