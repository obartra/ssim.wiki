# SSIM.js

Compare two decoded RGBA images synchronously and get a structural-similarity
score plus a local map. The same API works in Node.js and evergreen browsers,
with TypeScript declarations and no runtime dependencies.

**This is the prepared, unpublished 4.x documentation.** The last checked stable
npm release is **3.5.0**. Its shared API works, but the new `gaussian` author profile
and 4.x behavior are not available by installing 3.5.0. Nothing in this local wiki
refresh has been published.

For installation and a first complete call, start with the
[README quick start](https://github.com/obartra/ssim/blob/master/README.md#quick-start). To use the new profile now,
[build and install the local candidate](https://github.com/obartra/ssim/blob/master/README.md#try-the-candidate-locally).
Then choose the task below.

## Start with the task

| Task                                                   | Read                                                                                                     |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| Compare decoded pixels and understand the result       | [Usage](https://github.com/obartra/ssim/wiki/Usage)                                                                                     |
| Load files, use Canvas, or move work off the UI thread | [Node and browsers](https://github.com/obartra/ssim/wiki/Node-and-Browsers)                                                             |
| Choose a reference-faithful or compatible profile      | [Algorithms](https://github.com/obartra/ssim/wiki/Algorithms) and [FAQ](https://github.com/obartra/ssim/wiki/FAQ)                                                      |
| Check numerical correctness against the papers         | [Author-reference fidelity](https://github.com/obartra/ssim/wiki/Reference-fidelity) and [Results validation](https://github.com/obartra/ssim/wiki/Results-Validation) |
| Compare throughput without mixing metrics              | [Library comparison](https://github.com/obartra/ssim/wiki/Comparison) and [Performance](https://github.com/obartra/ssim/wiki/Performance)                              |
| Upgrade from the published package                     | [Migration](https://github.com/obartra/ssim/wiki/Migration)                                                                             |

## Choose a profile

In the 4.x candidate, `{ ssim: 'gaussian' }` selects the authors' Gaussian settings,
including corrected MATLAB luminance and sampling alignment. The recorded full
reference run reproduces all 1,167 published LIVE/IVC scores to floating-point
precision. See the linked study for exact error bounds, settings and limitations.

`ssim(a,b)` still uses Weber for compatibility. `fast` and `original` retain the
old Gaussian pipeline; Bezkrovny offers coarse blocks. Their outputs are not all
numerically interchangeable. A score is not a percentage or an exact-byte equality
assertion, and `mssim` does not mean the separate MS-SSIM algorithm.

## Contribute and maintain

- [Validation](https://github.com/obartra/ssim/wiki/Validation): equations, full maps, published scores, package and browser gates.
- [Contributor agreements](https://github.com/obartra/ssim/wiki/Contributors): attribution, original terms and prepared signing enforcement.
- [Dependencies](https://github.com/obartra/ssim/wiki/Dependencies): tool/dependency decisions and retired code.
- [Modernization](https://github.com/obartra/ssim/wiki/Modernization): architecture and the local candidate.
- [Release](https://github.com/obartra/ssim/wiki/Release), [release status](https://github.com/obartra/ssim/wiki/Release-status) and [setup access](https://github.com/obartra/ssim/wiki/Setup-access): verified local evidence and remaining external steps.
- [All-mode study](https://github.com/obartra/ssim/wiki/All-mode-optimization): dated optimization experiments.

Historical plots remain in [Results validation](https://github.com/obartra/ssim/wiki/Results-Validation) with
clear provenance. They do not override the new published-reference checks.
