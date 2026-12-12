# Blender assets

- Use an explicitly supplied .blend first; otherwise search relevant project directories for existing editable sources before creating replacements. Inspect actual target data, not just filenames. Reuse compatible models, rigs and Actions.
- Inspect only task-relevant properties: armature, bone/controller hierarchy, IK/FK, meshes, weights, constraints, drivers, shape keys, modifiers, Actions/NLA, links, collections and export settings as applicable. Never assume rig names or transfer Actions blindly.
- Prefer Blender MCP for interactive asset work when available and suitable; otherwise use Blender Python or background CLI. Use existing tools and direct operations before creating new tooling. If no workable tool exists, follow the stop conditions in [SKILL.md](../SKILL.md); do not claim Blender was used.
- Preserve naming, materials, rig constraints, weights, reference paths and unrelated assets. Watch shared Actions/data blocks; avoid unnecessary duplication or dense keyframes. Back up unique sources before risky changes.
- For animation, use [animation](animation.md) and [testing](testing.md). Scale pose blocking, curve refinement, deformation and playback checks to the requested result.
- Save editable sources and organize Actions/collections consistently. Bake only as needed; verify required exports against source motion.

Example: Adding a walk cycle to a supplied rig requires inspecting its relevant controls and Actions, not rebuilding the character or scanning every asset.
