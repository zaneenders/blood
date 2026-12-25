# Maintaining the Pico 2 branch

Merge upstream `dev` into `embedded` without rewriting published history.
Keep release candidates pinned to specific commits. Work in a
separate worktree with its own .blood store. Keep application code, SDK setup,
board addresses and USB recovery in the firmware project.

## Pin and patch inventory

The current integration tracks upstream dev at `5fcd40fb`. Use the seed
recorded in `.github/release/seed.json` (v0.0.22 for this integration).
The earlier candidate 0.0.20003 was built at 7cc8b8c7 on v0.0.20.
Keep its compiler and sealed std-store together for rollback. Build each
new pair in a fresh directory and leave the host default unchanged.

| Commit | Scope | Retirement condition |
| --- | --- | --- |
| 472be41d | Imported blood-pico/toolchain/blood-v0.0.20.patch including Cortex-M33 hard-float ABI, freestanding linkage and native Thumb-2 archive writer | Upstream release builds both board programs with strict native emission and passes the ARM model |
| 75e61c54 | PR 1406 from 097f45f6, volatile intrinsics, BIR, effects, VM, prover and LLVM | Upstream release has equivalent access semantics and rejects split M33 doublewords |
| b81961e7 | Thumb-2 volatile lowering and tests | Native backend passes the repeated access and rejection probes |
| 40138019 | std.mmio bindings | Released std has equivalent capability-checked calls and firmware has migrated |

Imported patch SHA-256 is
`f6042432d8db06ba198049bae84077cbe543ad589a8f01998f7433c663f8d627`.
It is already applied. The older cortex-m33 fork lacks the native emitter.
The dev integration uses the current frame layout and compile-time
nondeterminism checks. Both LLVM operations are impure, even when the
loaded value is discarded. The Cortex-M33 target uses a bare-metal
runtime contract and the EABI hard-float environment in the target contract.

## Bootstrap in isolation

Run from the embedded branch with a fresh output directory. Build the compiler
before exposing new intrinsic declarations to the stock seed. Use the repository bootstrap script to stage a copy without the new
MMIO declarations. Build the matching standard library from the full tree.

```sh
set -e
out=$(mktemp -d)
prefix="$out/candidate"
seed="$HOME/.blood/toolchains/v0.0.22/blood"
mkdir "$prefix"
export BLOOD_TOOLCHAIN=local
tools/stage-bootstrap-ws.sh "$out/bootstrap"
mv "$out/bootstrap/std/mmio.blood" "$out/mmio.blood"
(
  cd "$out/bootstrap"
  "$seed" load --stage-only .
  "$seed" build --release blood.drive.main -o "$prefix/blood"
)
"$prefix/blood" build --std-store "$prefix/std-store"
"$prefix/blood" load --stage-only .
"$prefix/blood" test -k volatile compiler/
"$prefix/blood" test compiler/emit/thumb2/
"$prefix/blood" check compiler/ std/mmio.blood
"$prefix/blood" lint compiler/ std/mmio.blood
```

Use the absolute compiler path with `BLOOD_TOOLCHAIN=local` to suppress
automatic downloads when testing an isolated pin. In a copied firmware
package set the toolchain to the candidate, point CMake's BLOOD_EXECUTABLE
at that binary and use a fresh build directory.

## Acceptance

Use `build heartbeat --target cortex-m33 --emit staticlib --dev --no-fallback`
and require the native Thumb-2 banner. Run the heartbeat tests and LED bench
ARM model. Inspect archives with `arm-none-eabi-objdump -dr`. For each of
u8, u16 and u32 compile two reads of the same address (discard the first)
and two identical writes. Expect two each of LDRB/STRB, LDRH/STRH and
LDR/STR in source order. Compile u64 read and write separately and require
both to fail. Check the RAM UF2 family, every block range, SDK initialization,
USB reset handler and observed GP25 writes before hardware testing.

A local FFI export with no declared needs can provide its board service and
std.Unsafe together, then pass them to helpers via needs. Use std.mmio only
at valid nonzero, naturally aligned addresses that fit the target. M33 uses
the low 32 bits. Check the peripheral's supported width and access direction.
Volatile provides no synchronization or ordering against ordinary memory.

## Updating and retiring

1. Record the old base and tip. Fast-forward the fork's dev branch from
   upstream. Merge that exact commit in a clean embedded worktree. Keep
   upstream changes and port only the missing downstream functionality.
   Check for release-specific backports that no longer apply.
2. Resolve conflicts in the new release's owners. Recheck effects, purity,
   intrinsic IDs, wire compatibility, ABI and backend routing. Review the
   remaining diff against the new upstream commit. Refresh this inventory, seed,
   bootstrap revision and local candidate number.
3. Drop a patch once its retirement gate passes without it. Keep regression
   coverage and migrate callers in the same update. Seal a fresh store,
   repeat acceptance and record tool versions, commit IDs and checksums.
   Change downstream pins together only after a board smoke test. Keep the
   previous pair available for rollback.
