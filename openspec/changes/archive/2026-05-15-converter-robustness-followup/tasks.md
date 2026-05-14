## 1. Contract And Documentation

- [x] 1.1 Document the current converter contract for `mujoco_inputs`, `scene`, collision stripping, and visual-authoritative mesh handling in the converter docs.
- [x] 1.2 Add documentation that marks multiple top-level `mujoco_inputs` blocks as invalid in the current contract and explains that future multi-block support is deferred.
- [x] 1.3 Add documentation that separates the current collision-handling convention from the future design direction for distinct visual and collision mesh pipelines.

## 2. Validation And Diagnostics

- [x] 2.1 Tighten `parse_inputs_xml()` to detect multiple top-level `mujoco_inputs` blocks and emit an actionable error instead of selecting one implicitly.
- [x] 2.2 Preserve and standardize duplicate-sub-block validation for `raw_inputs` and `processed_inputs`, including clearer error wording.
- [x] 2.3 Add explicit validation for ambiguous or conflicting `processed_inputs` entries that currently overwrite or fall through silently.
- [x] 2.4 Add explicit diagnostics for unsupported `processed_inputs` tags and ensure they surface before downstream MJCF generation.
- [x] 2.5 Verify that valid existing converter inputs continue to follow the current visual-authoritative conversion path unchanged.

## 3. Regression Coverage

- [x] 3.1 Add parser tests for multiple top-level `mujoco_inputs` blocks being rejected.
- [x] 3.2 Add tests for duplicate and conflicting processed-input entries to lock in the new validation contract.
- [x] 3.3 Add tests for unsupported processed-input tags and their expected diagnostics.
- [x] 3.4 Add regression tests that confirm current valid visual-mesh-based inputs still convert under the existing semantics.
