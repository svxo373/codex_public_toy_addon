# Toy versioning

The current release series is `v15`. For each subsequent Toy update, increment the suffix in the public version: `v15.1`, `v15.2`, and so on. Change the number immediately after `v` only when the user explicitly requests it, and start that series without a suffix.

Use the public version in the pack display names and use filenames such as `toy_v15.1.mcaddon`. Use Bedrock manifest versions `[1, 15, 0]` for `v15`, `[1, 15, 1]` for `v15.1`, and so on. For every addon modification, however small, generate fresh UUIDs for both pack headers and every module, and update pack UUID dependencies to the new counterpart UUID. Synchronize pack, module, and pack dependency versions. Run every new or modified addon in BDS before delivery, inspect startup/content/script logs, and exercise changed features where possible. Report any errors and any client-only behavior that was not tested.

Current Block Mesh release: `toy_block_mesh_v15.15_inertial_drag.mcaddon` (v15.15); next change is v15.16. The historical Toy+city package `toy_v15.1_city_generation.mcaddon` belongs to the earlier Toy/VHS branch; do not confuse it with the active Block Mesh line. Existing historical downloads are published unchanged.

The user allows physical correction only at angle boundaries. The v15.9 implementation changes native rider offsets once per 15-degree angle bucket, with no rotation teleports or per-tick position/velocity servo. Same-bucket requests must not change links. Preserve BDS collision, projectile-hit, restart, and max-capacity regression coverage.

v15.10 removes all connector and hub actors. Use direct block-to-block native riders with six face seats, predefined occupied-face/pitch/roll presets, and native per-block yaw. N blocks must produce exactly N actual block actors. Preserve no-teleport/no-servo constraints and the BDS six-face, multilevel, projectile, 128-block and restart regressions.

Restore stored parent/face seating order once on entity load; use a bounded deferred remount instead of any periodic repair. v15.10 passed 21 BDS tests and restart validation across four bodies totaling 154 actual block entities.

v15.11 addresses client-loading weight: seven child-count actor types share deduplicated seat arrangements; keep the compact per-face visual selectors and lookup-defined rider order. Rotation is asynchronous and all callers must await its finite detach/remount procedure. BDS checks do not establish that the reported client crash is fixed.

## Numbered joints and gravity (v15.12)

- Current release is v15.15, `/workspace/toy_block_mesh_v15.15_inertial_drag.mcaddon`; next functional edit is v15.16. Source remains `/workspace/toy-block-mesh-v15.7`.
- `toy_mesh:joint` is the one added mesh-compatible custom block, rendered through the quartz-block actor appearance. Edit its number 1–999 with empty-hand interaction before conversion. The last edited joint in a selection is the body root, enabling internal secondary joints to host children.
- Previously registered body is parent. Matching numbers on distinct bodies snap only within 1.05 blocks; two per number, third busy. Child endpoint must be that body's actual root. Connections form an acyclic tree. No helper actors; reserve one final zero-offset native rider seat per block after internal face seats.
- Pair-only 5×5×5 overlap exemption: directly linked bodies may overlap only inside their pivot cube. Never globally zero collision boxes or hitboxes. Keep terrain, unrelated-body support, receiving collision and projectile hits. The filter belongs to the contact/pose solver; native boxes remain.
- Gravity/torque are a custom full-cell approximate simulation: gravity forces each tick, conditional terrain/body contact impulses and small restitution, gravity torque when the upstream assembly is supported, quantized 15° native pose changes. No rotation teleports, target-position/velocity servo, helper actors, or continuous link repair.
- Explicit menu rotations share the pose contact filter and reset angular momentum. Same-bucket calls must preserve links. Root's own body still rotates together; numbered joints articulate separate bodies.
- During loading, pause custom physics until a coalesced finite batch has restored all internal seat orders and external zero-seat joints. Bounded retries may wait for actor loading; never replace this with periodic drift repair. Earlier restart failure was caused by gravity running before complete seating restoration.
- Maintain lightweight seven actor types, 3964 native face arrangements, compact synced visual selectors, original city resources and 1325 vanilla catalog. Terrain contact is full-cell approximation, not shape-aware full rigid-body physics. Client import/UI/rendering remains unverified. Automatic old-entity migration, drag input and detach tool are not implemented.

## Press/release movement (v15.13)

- Current release: v15.15, `/workspace/toy_block_mesh_v15.15_inertial_drag.mcaddon`; next functional revision v15.16. Keep the v15.12 archive immutable.
- `toy_mesh:move` is the dedicated long-use movement handle. Native itemStartUse applies one .14 impulse using the press-time view direction; itemStopUse/itemReleaseUse/itemCompleteUse apply one release brake. Duplicate starts/releases are idempotent. No continuous force, target-position tracking, camera following or per-tick velocity servo.
- `move-input.js` remembers one selected body per player in session memory. Conversion selects and gives one handle if inventory allows; normal amethyst use selects/gives the handle instead of the old push/stop toggle. Sneaking amethyst menus remain. A ray hit on an owned body may change selection; otherwise reuse stored selection. Ray distance 16, root control range 32. Other owners are rejected.
- Resolve numbered joint parent ancestry to the actual top assembly root, with cycle/ownership checks. Native block seating and hitboxes remain unchanged. N blocks remains N actors.
- Release/brake on hotbar slot change, dimension change, range/item invalidation, player death or leave. Same-slot notification must not cancel a just-started use. The 5-tick validator only ends invalid input once; it never moves/follows a body. Release resumes ordinary gravity rather than suspending the body.
- Use stable @minecraft/server 2.8.0 in production. The holdable item uses a zero-nutrition always-usable long-use component and self-conversion; do not ship simulated-player/GameTest imports, dependency, or test scripts.
- BDS 1.26.71.1: final 13 movement tests using native simulated-player press/release, 15 existing joint/physics regressions, and paired-body restart passed. Test harness waits for the engine item-reuse interval before beginning another simulated use. Actual mobile touch UI/rendering remains unverified.

## Held-root gravity exemption (v15.14)

- Current release: v15.15 (`/workspace/toy_block_mesh_v15.15_inertial_drag.mcaddon`); next functional revision v15.16. Keep earlier archives immutable.
- Preserve v15.13 selection policy: a clicked connected limb resolves to the actual top assembly root. This release does not re-root the joint tree at an arbitrary clicked limb.
- `joints.js` tracks held roots in a transient Set, not saved entity flags. Only the held root skips its normal gravity force. Treat it as supported so unheld descendant bodies continue gravity torque in midair. Do not propagate the exemption to their body IDs or unrelated bodies; do not sum descendant weight into root lifting load.
- On press, one clearVelocity cancels old falling momentum, setBodyHeld enables the exemption, and the existing one-shot .14 view-direction impulse starts movement. On release/cancellation, clear the exemption before the one-shot brake; normal gravity resumes immediately. Roll back the exemption if press setup fails.
- Held bodies still use terrain/body contact filtering. Add bounded vertical contact impulses for floor/ceiling crossings; retain native collision/hitboxes and the linked-pivot overlap filter. A terrain collision constraint may stop movement, even though child mass does not slow lifting.
- No hover-coordinate lock, per-tick target-velocity clamp, continuous following, helper actors, or rotation teleports. Gravity omission is not position correction; actual press-time pitch can produce constant vertical movement.
- Client mobile UI/rendering remains unverified. Do not claim a specific screen coordinate or hovering position lock.

- Final BDS 1.26.71.1 validation: 7 held-gravity cases, 13 movement cases, 15 joint/physics regressions (35 total) and paired-body restart passed. Test harness adjusts expected drift for the actual press-time view pitch; no gravity or child-weight acceleration is allowed.

## Inertial aim drag (v15.15)

Current release v15.15: /workspace/toy_block_mesh_v15.15_inertial_drag.mcaddon. Next functional revision v15.16. The user's explicit request for continuous aim tracking supersedes the old one-shot/no-follow movement restrictions. Rotation still uses finite native 15-degree seating changes with no teleports or periodic seat repair.

- During a hold, remember initial eye-to-grab-point distance and a root-relative grab offset. Spring force is position error × .05 minus velocity × .4, with error magnitude capped at 2.4 and impulse magnitude capped at .08. This is a continuous force controller authorized for movement; no direct location/velocity assignment or teleport.
- Physics calls the held controller BEFORE contact resolution. Predict next velocity as native velocity + returned input impulse when sweeping contacts; reading native getVelocity immediately after applyImpulse did not reliably include pending force and originally permitted wall creep. Do not regress this ordering.
- Preserve held-root-only gravity exemption, top-assembly-root selection and unheld child torque. Force control stops on release/cancellation and preserves momentum. Ground friction damps unheld horizontal motion; gravity resumes. Old tests expecting one-shot movement, no camera steering, or instant braking are obsolete.
- Prioritize direct entity interaction target (short TTL), then exact ray hits, then a forgiving cone over actual owned block actors. Ray range 16, cone radius .65 + .045×distance capped at 1.3. Terrain occlusion rejects new targets behind walls. Rank cone candidates by normalized miss then distance. Remember target and lock it through each hold. If press has no target, retain pending native hold and acquire when aim becomes valid.
- Only the move tool has the improved aim acquisition; preserve sneak amethyst menus and native actor/catalog/city assets. Pending input cancels on release or slot change. Do not ship GameTest dependencies/test entry points. Actual mobile GUI/rendering remains unverified.

Final BDS 1.26.71.1: 11 inertial drag tests, 15 joint/physics regressions (26 total), and paired-body restart passed. Client mobile UI/rendering remains unverified.
