## ADDED Requirements

### Requirement: Multiple `mujoco_inputs` blocks SHALL compose deterministically
The converter SHALL accept multiple top-level `mujoco_inputs` blocks in a selected URDF source by normalizing them into one effective input container before downstream conversion stages consume raw, processed, or scene inputs. Standalone `mujoco_inputs` XML sources SHALL remain single-container sources.

#### Scenario: Multiple blocks are normalized in document order
- **WHEN** the selected conversion input contains multiple top-level `mujoco_inputs` blocks
- **THEN** the converter normalizes them in the order they appear in the selected XML document
- **AND** downstream conversion stages consume the normalized effective inputs instead of selecting a single source block

#### Scenario: Single block behavior remains valid
- **WHEN** the selected conversion input contains one top-level `mujoco_inputs` block
- **THEN** the converter preserves the existing single-block conversion behavior

#### Scenario: Standalone inputs remain single-container
- **WHEN** the selected conversion input is a standalone `mujoco_inputs` XML document
- **THEN** the converter parses that document as one input container

### Requirement: Processed inputs SHALL compose by append-and-validate
The converter SHALL compose `processed_inputs` children from all top-level `mujoco_inputs` blocks by appending them in document order and then applying converter-aware validation to the effective processed-input list.

#### Scenario: Non-conflicting processed inputs compose
- **WHEN** multiple `mujoco_inputs` blocks contain `processed_inputs` children with distinct converter uniqueness keys
- **THEN** the converter includes all of those processed-input directives in the effective processed-input list
- **AND** the directives are processed before downstream MJCF generation

#### Scenario: Conflicting processed inputs fail before conversion
- **WHEN** composed `processed_inputs` contain duplicate or conflicting entries for the same current uniqueness key
- **THEN** the converter fails before downstream MJCF generation
- **AND** the diagnostic identifies the processed-input category and conflicting key

### Requirement: Scene inputs SHALL compose separately from raw inputs
The converter SHALL compose `scene` children from all top-level `mujoco_inputs` blocks into one effective scene input in document order and SHALL NOT rely on first-block-wins selection for scene parsing.

#### Scenario: Scene fragments from multiple blocks compose
- **WHEN** multiple `mujoco_inputs` blocks contain `scene` children
- **THEN** the converter includes the scene children from each block in document order in the effective scene input

#### Scenario: Scene parsing uses the same normalized container as input parsing
- **WHEN** raw, processed, and scene data are parsed from a URDF containing multiple `mujoco_inputs` blocks
- **THEN** the converter applies one normalized block model for all three categories
- **AND** scene extraction does not select only the first `mujoco_inputs` block

### Requirement: Raw inputs SHALL compose only under documented safe rules
The converter SHALL treat `raw_inputs` as an escape hatch and SHALL compose raw MJCF fragments only under documented shallow merge rules. Ambiguous raw-input composition SHALL fail early with an actionable diagnostic instead of relying on downstream MuJoCo parsing.

#### Scenario: Appendable raw sections compose in document order
- **WHEN** multiple `raw_inputs` blocks contain appendable raw sections such as `actuator`, `sensor`, `tendon`, `equality`, or `contact`
- **THEN** the converter merges their child elements into the corresponding effective section in document order
- **AND** the converter rejects conflicting duplicate child entries when a documented uniqueness key applies

#### Scenario: Conflicting singleton raw sections are rejected
- **WHEN** multiple `raw_inputs` blocks define conflicting singleton or policy-like sections such as `option`
- **THEN** the converter fails before downstream MJCF generation
- **AND** the diagnostic tells the author to keep the global setting in one effective location

#### Scenario: Global singleton conflicts are detected across scene and raw inputs
- **WHEN** composed `scene` and `raw_inputs` content define conflicting global singleton sections such as `option`
- **THEN** the converter fails before downstream MJCF generation
- **AND** the diagnostic identifies the global section that is defined in more than one effective location

#### Scenario: Ambiguous raw sections are rejected instead of deep-merged
- **WHEN** multiple `raw_inputs` blocks define repeated ambiguous complex sections such as `default` or repeated unknown raw sections
- **THEN** the converter fails before downstream MJCF generation unless the implementation can prove the repeated sections are identical under a documented comparison
- **AND** the diagnostic identifies the repeated section that cannot be merged safely

### Requirement: Documentation SHALL guide authors away from raw-input overuse
The converter documentation SHALL describe the multi-block composition contract and SHALL keep the authoring guidance that `raw_inputs` should remain minimal, `processed_inputs` should be preferred for converter-aware behavior, and `scene` should hold scene-level content.

#### Scenario: Multi-block docs explain safe composition boundaries
- **WHEN** an author consults the converter documentation for embedded MuJoCo inputs
- **THEN** the documentation describes document-order multi-block composition
- **AND** it distinguishes `processed_inputs`, `scene`, and `raw_inputs` composition rules

#### Scenario: Raw-input conflict docs include recovery guidance
- **WHEN** the documentation describes raw-input conflicts such as duplicate `option` or repeated `default`
- **THEN** it explains that the author should consolidate shared global settings, use `scene` for scene-level content, or prefer `processed_inputs` for converter-aware features
