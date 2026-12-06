# Hybrid wave translation

## Scope

The adapter-wide wave setting is not changed. A thread-local RAII guard selects the Wave32 translation forms for the following four container hashes only:

| BLAKE3 prefix | Stock Wave64 emission error |
| --- | --- |
| `b22a16a178976e1b` | FP16 wave sum in partial execution mask |
| `a26a38d61f256901` | FP16 wave sum in partial execution mask |
| `926c46bab3b86bd6` | Lane mask read as data across lanes |
| `6871d6e4b3ac9a10` | Lane mask read as data across lanes |

The scope covers runtime translation, rule fingerprint calculation, and the offline `translate` command. It restores the previous thread-local value on exit, including unwinding, and cannot move to another compiler thread. The existing lane-pair lowering precedence is preserved. The shader cache fingerprints translator source changes, so stock cached results cannot silently substitute for these translations. The first run may take longer.

This is a targeted compatibility workaround, not a general Wave64 compiler fix. It uses existing upstream translation routines and the existing shader replacement interface. No game data is modified; no new shaders are bundled by this patch.

## Reproduction

With your own locally available shader containers, place the four affected containers in a local directory (do not upload them). Keep the working runtime's replacement directory configured, and run the following with both the original and hybrid binaries from their respective runtime directories:

    $env:LARP_HOST_MAX_WAVE = '64'
    $env:LARP_SHADER_REPLACE = 'C:\path\to\your\runtime\bin\shader-replace'
    .\larp.exe translate --validate --pipelines --list C:\path\to\local\containers

The expected result on the tested RX 9070 XT is `0 emitted of 4 compute programs` for stock Wave64 and `4 emitted of 4 compute programs; 4 validated, 4 pipelines` for hybrid. Check individual hash lines and shader replacement warnings rather than relying on the CLI exit code. For an additional reference, stock `LARP_HOST_MAX_WAVE=32` should emit all four too. A directory of unrelated control containers should produce equivalent translation results for stock Wave64 and hybrid.

For a live comparison use the same runtime, driver, save, settings and route; disable frame generation and finish pipeline warmup before collecting timings. Look for `shader: does not translate` in the runtime log and inspect facial animation during the same cutscene. Do not use menu FPS as gameplay data.

## Reporting regressions

Include GPU, driver, operating system, base Larp version, render scale, frame generation setting, and relevant log excerpts (remove personal paths). State whether the problem also occurs on stock Wave64 or forced Wave32. Do not attach game files or shader containers.
