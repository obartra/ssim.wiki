# SSIM.js

Compare two decoded RGBA images synchronously and get a structural-similarity
score and an optional local map. The same API works in Node.js and evergreen browsers,
with TypeScript declarations and no runtime dependencies. Use `{ map: true }`
when you need local scores; the default returns the mean score.

[Quick start](https://github.com/obartra/ssim/blob/master/README.md#quick-start) · [Interactive demo](https://github.com/obartra/ssim/blob/master/demo/README.md) · [API](https://github.com/obartra/ssim/wiki/Usage)

Version 4 defaults to the original authors' Gaussian SSIM reference, with
MATLAB-compatible luminance and scale alignment. Consumers need no runtime dependencies. The complete core is 4.91 KiB gzip;
[measured bundle sizes](https://github.com/obartra/ssim/blob/master/docs/bundle-size.json) include the optional browser entry.

## Start with the task

| Task                                                     | Read                                                                                                     |
| -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Compare decoded pixels and understand the result         | [Usage](https://github.com/obartra/ssim/wiki/Usage)                                                                                     |
| Load files, use Canvas, or move work off the UI thread   | [Node and browsers](https://github.com/obartra/ssim/wiki/Node-and-Browsers)                                                             |
| Choose a reference-faithful or compatible profile        | [Algorithms](https://github.com/obartra/ssim/wiki/Algorithms) and [FAQ](https://github.com/obartra/ssim/wiki/FAQ)                                                      |
| Check numerical correctness against the papers           | [Author-reference fidelity](https://github.com/obartra/ssim/wiki/Reference-fidelity) and [Results validation](https://github.com/obartra/ssim/wiki/Results-Validation) |
| Compare throughput without mixing metrics                | [Library comparison](https://github.com/obartra/ssim/wiki/Comparison) and [Performance](https://github.com/obartra/ssim/wiki/Performance)                              |
| Evaluate screenshot, compression and duplicate workflows | [Measured applications](https://github.com/obartra/ssim/wiki/Applications)                                                              |
| Upgrade from the published package                       | [Migration](https://github.com/obartra/ssim/wiki/Migration)                                                                             |

## Choose a profile

`ssim(a,b)` selects the author-reference Gaussian profile. The published LIVE/IVC
validation checks all 1,167 scores to floating-point precision; see the study for
exact bounds and settings. Use `{ ssim: 'weber' }` for the previous default pipeline.
`fast` and `original` retain legacy Gaussian behavior; Bezkrovny provides coarse
blocks. Their scores are not all interchangeable.

A score is not a percentage or exact-pixel equality check. `mssim` means mean
SSIM, not the separate MS-SSIM algorithm. See [Migration](https://github.com/obartra/ssim/wiki/Migration) when
upgrading existing thresholds and [browser loading](https://github.com/obartra/ssim/wiki/Node-and-Browsers)
for convenient URL/File input, Canvas and workers.

## Contribute and maintain

- [Validation](https://github.com/obartra/ssim/wiki/Validation): equations, full maps, published scores, package and browser gates.
- [Contributor agreements](https://github.com/obartra/ssim/wiki/Contributors): attribution, original terms and prepared signing enforcement.
- [Dependencies](https://github.com/obartra/ssim/wiki/Dependencies): tool/dependency decisions and retired code.
- [Modernization](https://github.com/obartra/ssim/wiki/Modernization): architecture and implementation.
- [Release](https://github.com/obartra/ssim/wiki/Release), [release status](https://github.com/obartra/ssim/wiki/Release-status) and [setup access](https://github.com/obartra/ssim/wiki/Setup-access): verified local evidence and remaining external steps.
- [All-mode study](https://github.com/obartra/ssim/wiki/All-mode-optimization): dated optimization experiments.

Historical plots remain in [Results validation](https://github.com/obartra/ssim/wiki/Results-Validation) with
clear provenance. They do not override the new published-reference checks.
