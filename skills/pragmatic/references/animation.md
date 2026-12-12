# Animation

Create readable motion with intent, force, weight and coherent form. Match the requested realism, stylization, medium and use (gameplay, cinematic, loop or other). Inspect the actual anatomy, mechanics and controls; animate relevant chains only.

## Motion and acting

- Apply the 12 animation principles where useful: squash/stretch with volume, anticipation, staging, pose-to-pose or straight-ahead, follow-through/overlap, slow in/out, arcs, secondary action, timing/spacing, exaggeration, solid form and appeal. Do not apply every effect mechanically.
- Identify support, center of mass, driving parts and force transmission. Establish weight transfer, acceleration, momentum, contact, recovery and settling; distinguish active motion from inertia. Avoid unintended floating, snaps, abrupt reversals, impossible twists and deformation collapse.
- Use clear silhouettes, line of action, purposeful poses, gaze and asymmetry where applicable. Coordinate primary and secondary motion with appropriate offsets and damping. Keep intentional holds and restrained, characterful idles rather than constant random oscillation.

## Anatomy and mechanics (apply only where relevant)

- Bipeds and anthropomorphic characters: coordinate pelvis, torso, limbs and head; establish balance, stance/swing, foot plants and arm counter-motion as appropriate.
- Quadrupeds and other multilegged creatures: use anatomy-appropriate gait, footfall sequence, fore/hind coordination, propulsion, weight transfer and body bob/roll/pitch. Stabilize feet, paws or hooves during contact; coordinate spine, shoulders, pelvis and neck.
- Flying, swimming and unusual creatures: follow actual appendage mechanics, propulsion, balance and relevant environmental forces. Coordinate wing strokes, glides, body response or other locomotion as appropriate to the design.
- Mechanical characters and objects: respect pivots, joint limits, linkages, rigidity, inertia and intended actuation; avoid organic deformation unless stylistically intended.
- Coordinate supported face, ears, hair, mane, tail, wings, clothing and accessories only where present and relevant. Never assume bone names or invent unsupported controls. Choose IK/FK or hybrids for actual contact, pivots and rig constraints.

## Implementation and refinement

Block primary poses and timing before details when complexity warrants it. Refine breakdowns, spacing, arcs, tangents, holds, overshoot and transitions as needed; avoid uniform easing or linear interpolation by default. For gameplay, consider responsiveness, loops, root/in-place motion and blends where required. For continuous rotations (e.g. a backflip), preserve direction and trajectory through all phases; avoid mirrored poses or abrupt reversals. Review playback using relevant viewpoints and [testing](testing.md). Stop when requested visual/technical criteria are met; generated keys alone are not visual proof.
