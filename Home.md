# SSIM.js

SSIM.js compares decoded RGBA images synchronously in Node.js and browsers, with
TypeScript declarations and no runtime dependencies. Image loading is separate.

- [Usage](https://github.com/obartra/ssim/wiki/Usage): inputs, options, outputs, and score interpretation.
- [Node and browsers](https://github.com/obartra/ssim/wiki/Node-and-Browsers): complete image-loading examples.
- [Migration](https://github.com/obartra/ssim/wiki/Migration): the proposed 4.x contract and platform changes.
- [Author-reference fidelity](https://github.com/obartra/ssim/wiki/Reference-fidelity): published scores, paper conventions, and human-rating validation.
- [Library comparison](https://github.com/obartra/ssim/wiki/Comparison): reproducible timings, native/JS alternatives, and metric/output differences.
- [Algorithms and equivalence](https://github.com/obartra/ssim/wiki/Algorithms): the SSIM equation, weighting/sampling, and full-map corpus evidence.
- [All-mode optimization](https://github.com/obartra/ssim/wiki/All-mode-optimization): broader references, paired timings, and the decision to retain `fast`.
- [Performance](https://github.com/obartra/ssim/wiki/Performance): measured JS improvements and excluded WASM/Go experiments.
- [Validation](https://github.com/obartra/ssim/wiki/Validation): numerical, package, browser, and research checks.
- [Results validation](https://github.com/obartra/ssim/wiki/Results-Validation): historical scientific comparisons.
- [Contributor agreements](https://github.com/obartra/ssim/wiki/Contributors): existing terms and automated signing/check setup.
- [FAQ](https://github.com/obartra/ssim/wiki/FAQ): interpretation and reproducing reference results.
- [Dependencies](https://github.com/obartra/ssim/wiki/Dependencies) and [Setup access](https://github.com/obartra/ssim/wiki/Setup-access): obsolete-code cleanup and release credentials/configuration.
- [Modernization](https://github.com/obartra/ssim/wiki/Modernization) and [Release](https://github.com/obartra/ssim/wiki/Release): implementation and release status.

This local wiki refresh accompanies `4.0.0-next.0`; neither the candidate nor these
wiki edits are published. The npm baseline used for compatibility is 3.5.0.
The proposed 4.x release targets Node 22.14+ and evergreen browsers with ES2022
output, ESM/CommonJS, and a browser script global. JavaScript remains synchronous;
WASM and a Go executable were excluded after end-to-end benchmarks.

For author-reference fidelity in the 4.x candidate, select
`ssim(a,b,{ssim: 'gaussian'})`. It reproduces all 1,167 published LIVE/IVC scores
within 7.25e-14 and their reported human-rating correlations. Existing Weber
defaults and legacy names remain compatible.
