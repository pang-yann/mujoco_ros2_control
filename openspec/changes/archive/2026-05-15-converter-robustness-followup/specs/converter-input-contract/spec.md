## ADDED Requirements

### Requirement: Explicit `mujoco_inputs` container validation
The converter SHALL accept at most one effective top-level `mujoco_inputs` container for a single conversion input source. If multiple top-level `mujoco_inputs` containers are present in the selected URDF or input XML source, the converter SHALL treat the input as invalid and emit an actionable error instead of selecting one implicitly.

#### Scenario: Single `mujoco_inputs` block is accepted
- **WHEN** the selected conversion input contains one top-level `mujoco_inputs` block
- **THEN** the converter parses that block using the documented `raw_inputs`, `processed_inputs`, and `scene` rules

#### Scenario: Multiple top-level `mujoco_inputs` blocks are rejected
- **WHEN** the selected conversion input contains more than one top-level `mujoco_inputs` block
- **THEN** the converter fails before conversion output is generated
- **AND** the reported error identifies that multiple top-level `mujoco_inputs` blocks are invalid in the current contract

### Requirement: Duplicate sub-blocks SHALL be rejected consistently
Within a selected `mujoco_inputs` container, the converter SHALL reject duplicate structural sub-blocks that are defined as singular by the current contract.

#### Scenario: Duplicate `raw_inputs` blocks are rejected
- **WHEN** a selected `mujoco_inputs` container contains more than one `raw_inputs` child
- **THEN** the converter fails with an actionable error that identifies duplicate `raw_inputs` blocks

#### Scenario: Duplicate `processed_inputs` blocks are rejected
- **WHEN** a selected `mujoco_inputs` container contains more than one `processed_inputs` child
- **THEN** the converter fails with an actionable error that identifies duplicate `processed_inputs` blocks

### Requirement: Processed input conflicts SHALL not fall through silently
The converter SHALL detect ambiguous or unsupported `processed_inputs` authoring patterns and report them explicitly instead of silently overwriting, ignoring, or shadowing entries.

#### Scenario: Repeated keyed processed entries are rejected
- **WHEN** `processed_inputs` contains repeated entries that target the same current uniqueness key for a processed input category
- **THEN** the converter fails or emits a documented validation diagnostic before conversion completes
- **AND** the diagnostic identifies the conflicting key and processed input category

#### Scenario: Unsupported processed input tags are reported
- **WHEN** `processed_inputs` contains a child tag that is not part of the documented converter-aware surface
- **THEN** the converter emits a documented validation diagnostic for the unsupported tag

### Requirement: Current mesh-source contract SHALL be documented and preserved for valid input
For currently valid input, the converter SHALL preserve the existing mesh-source semantics while documenting them explicitly for authors. The documented current contract SHALL state that URDF collision geometry is not used as an authoritative collision source in the current pipeline and that valid conversion behavior continues to derive mesh processing from the current visual-mesh flow.

#### Scenario: Valid existing visual-mesh-based input preserves conversion semantics
- **WHEN** a currently valid converter input uses the existing visual-mesh-based authoring pattern
- **THEN** the converter continues to generate MJCF through the current visual-authoritative pipeline
- **AND** the robustness follow-up does not require new authoring fields for that input to remain valid

#### Scenario: Author-facing documentation describes the current collision-handling convention
- **WHEN** an author consults the converter documentation produced by this change
- **THEN** the documentation explains that the current pipeline strips URDF collision geometry before conversion output is finalized
- **AND** the documentation distinguishes that current behavior from future possible support for separate visual and collision mesh pipelines

### Requirement: Validation improvements SHALL precede downstream fallback
The converter SHALL surface invalid authoring states at the earliest practical validation boundary instead of relying on later MuJoCo parsing, downstream post-processing, or implicit dictionary overwrite behavior.

#### Scenario: Invalid input is rejected before downstream conversion stages
- **WHEN** the converter encounters an invalid `mujoco_inputs` structure during parse or processed-input normalization
- **THEN** it fails before relying on downstream MJCF generation or post-processing to reveal the problem

#### Scenario: Valid input reaches downstream stages unchanged
- **WHEN** the input satisfies the documented converter contract
- **THEN** validation does not alter the accepted conversion path or downstream semantics for that input
