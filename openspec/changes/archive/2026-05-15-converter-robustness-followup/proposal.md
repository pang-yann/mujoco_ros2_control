## Why

The URDF-to-MJCF converter currently relies on several implicit conventions and silent fallbacks that make authoring errors hard to detect. We need a follow-up change that makes the current contract explicit, surfaces invalid configurations earlier, and creates a safer foundation for future converter extensions without changing the existing conversion semantics.

## What Changes

- Define and document the current converter contract around `mujoco_inputs`, scene inputs, collision stripping, and processed input handling.
- Add stronger validation rules and diagnostics for invalid or ambiguous converter input that currently falls through silently.
- Specify how the converter should report unsupported or conflicting `mujoco_inputs` structures, including multiple blocks and repeated entries.
- Preserve current mesh-source behavior for now while documenting a forward-looking design direction for future support of distinct visual and collision mesh pipelines.
- Add regression-oriented implementation guidance so future robustness work can improve warnings and errors without altering existing conversion semantics.

## Capabilities

### New Capabilities
- `converter-input-contract`: Defines the accepted converter input structure, required validation, and diagnostic behavior for `mujoco_inputs`, processed inputs, and other authoring-time conventions.

### Modified Capabilities

## Impact

- Affected code: `mujoco_ros2_control/scripts/make_mjcf_from_robot_description.py`, `mujoco_ros2_control/mujoco_ros2_control/urdf_to_mujoco_utils.py`, converter docs, and converter tests.
- Affected systems: URDF/xacro authoring workflow, MJCF generation workflow, and converter regression coverage.
- No dependency or API expansion is required for the initial follow-up; the main impact is clearer contracts, stricter validation, and better diagnostics.
