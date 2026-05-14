## 1. Parser Normalization

- [ ] 1.1 Add a normalization helper that collects all top-level `mujoco_inputs` blocks from supported input roots in document order.
- [ ] 1.2 Update `parse_inputs_xml()` to consume the normalized effective block model instead of rejecting multiple top-level blocks.
- [ ] 1.3 Update `parse_scene_xml()` to consume the same normalized effective block model instead of selecting the first `mujoco_inputs` block.

## 2. Composition Semantics

- [ ] 2.1 Compose `processed_inputs` children by appending in document order and preserving existing conflict validation.
- [ ] 2.2 Compose `scene` children from all blocks in document order.
- [ ] 2.3 Implement conservative `raw_inputs` composition for documented appendable sections.
- [ ] 2.4 Add early diagnostics for conflicting singleton raw sections such as `option`.
- [ ] 2.5 Add early diagnostics for conflicting singleton sections across effective `scene` and `raw_inputs` content.
- [ ] 2.6 Add early diagnostics for repeated ambiguous raw sections such as `default` or repeated unknown sections.

## 3. Regression Coverage

- [ ] 3.1 Add parser tests showing multiple compatible `mujoco_inputs` blocks normalize successfully.
- [ ] 3.2 Add tests showing conflicting composed `processed_inputs` still fail with category/key diagnostics.
- [ ] 3.3 Add tests for raw appendable-section composition.
- [ ] 3.4 Add tests for conflicting singleton raw sections and repeated ambiguous raw sections.
- [ ] 3.5 Add tests for conflicting singleton sections split across `scene` and `raw_inputs`.
- [ ] 3.6 Add tests confirming scene content from later `mujoco_inputs` blocks is no longer ignored.
- [ ] 3.7 Add tests confirming single-block inputs preserve existing behavior.

## 4. Documentation

- [ ] 4.1 Update `tools.rst` to replace the current single-block invalid rule with the multi-block composition contract.
- [ ] 4.2 Document the `processed_inputs`, `scene`, and `raw_inputs` composition rules.
- [ ] 4.3 Document recovery guidance for raw-input conflicts and reinforce that `raw_inputs` should remain minimal.
