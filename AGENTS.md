# Toy versioning

The current release series is `v15`. For each subsequent Toy update, increment the suffix in the public version: `v15.1`, `v15.2`, and so on. Change the number immediately after `v` only when the user explicitly requests it, and start that series without a suffix.

Use the public version in the pack display names and use filenames such as `toy_v15.1.mcaddon`. Use Bedrock manifest versions `[1, 15, 0]` for `v15`, `[1, 15, 1]` for `v15.1`, and so on. For every addon modification, however small, generate fresh UUIDs for both pack headers and every module, and update pack UUID dependencies to the new counterpart UUID. Synchronize pack, module, and pack dependency versions. Run every new or modified addon in BDS before delivery, inspect startup/content/script logs, and exercise changed features where possible. Report any errors and any client-only behavior that was not tested.

Current Block Mesh release: `toy_block_mesh_v15.11_lightweight.mcaddon` (v15.11); next change is v15.12. The historical Toy+city package `toy_v15.1_city_generation.mcaddon` belongs to the earlier Toy/VHS branch; do not confuse it with the active Block Mesh line. Existing historical downloads are published unchanged.

The user allows physical correction only at angle boundaries. The v15.9 implementation changes native rider offsets once per 15-degree angle bucket, with no rotation teleports or per-tick position/velocity servo. Same-bucket requests must not change links. Preserve BDS collision, projectile-hit, restart, and max-capacity regression coverage.

v15.10 removes all connector and hub actors. Use direct block-to-block native riders with six face seats, predefined occupied-face/pitch/roll presets, and native per-block yaw. N blocks must produce exactly N actual block actors. Preserve no-teleport/no-servo constraints and the BDS six-face, multilevel, projectile, 128-block and restart regressions.

Restore stored parent/face seating order once on entity load; use a bounded deferred remount instead of any periodic repair. v15.10 passed 21 BDS tests and restart validation across four bodies totaling 154 actual block entities.

v15.11 addresses client-loading weight: seven child-count actor types share deduplicated seat arrangements; keep the compact per-face visual selectors and lookup-defined rider order. Rotation is asynchronous and all callers must await its finite detach/remount procedure. BDS checks do not establish that the reported client crash is fixed.
