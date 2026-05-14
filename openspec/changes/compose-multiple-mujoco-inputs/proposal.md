## Why

The current converter contract rejects multiple top-level `mujoco_inputs` blocks, which is safe but limits modular URDF/xacro composition. We need an explicit composition contract that supports multiple blocks without turning raw MJCF fragments into silent precedence or downstream MuJoCo parse failures.

## What Changes

- Allow selected URDF inputs to contain multiple top-level `mujoco_inputs` blocks by normalizing them into one effective input container before conversion. Standalone `mujoco_inputs` XML remains a single container.
- Define document-order composition rules for `processed_inputs`, `scene`, and `raw_inputs`.
- Preserve the current processed-input conflict model: append processed entries, then reject duplicate or conflicting converter-aware keys before downstream MJCF generation.
- Add conservative `raw_inputs` handling with shallow section merging, singleton conflict diagnostics, and explicit rejection of ambiguous deep merges.
- Validate global singleton MJCF sections across the effective injected `scene` and `raw_inputs` content so examples such as gravity/options remain explicit and conflict-free.
- Keep the current recommendation that `raw_inputs` should remain minimal, while `processed_inputs` should be preferred for converter-aware features and `scene` should hold scene/world setup.
- Update converter docs and regression tests to describe and lock down the new multi-block behavior.

## Capabilities

### New Capabilities

- `mujoco-input-composition`: Defines how multiple `mujoco_inputs` containers are normalized, merged, and validated before conversion.

### Modified Capabilities

## Impact

- Affected code: `mujoco_ros2_control/mujoco_ros2_control/urdf_to_mujoco_utils.py`, `mujoco_ros2_control/scripts/make_mjcf_from_robot_description.py`, converter tests, and converter docs.
- Affected systems: URDF/xacro authoring workflow and MJCF generation workflow.
- No dependency changes are required.
- This is a converter contract change: inputs with multiple compatible blocks become valid, while ambiguous raw-input composition must fail with actionable diagnostics.
