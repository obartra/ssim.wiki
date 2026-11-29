# FAQ

## What input does the package accept?

Decoded RGBA pixels: `{ width, height, data }`. Use a Uint8ClampedArray, Uint8Array,
or Node Buffer with exactly `width * height * 4` bytes. Decode files and URLs first. See
[Node and browsers](https://github.com/obartra/ssim/wiki/Node-and-Browsers).

## Is SSIM a percentage? Can scores be negative?

SSIM is a similarity metric, not a percentage or probability. Negative scores are
possible. Calibrate any threshold against representative application data.

## Why do two environments give different results?

Check decoded pixels, color handling, alpha compositing, package version, algorithm,
grayscale conversion, and downsampling. The default Weber implementation approximates
SSIM; use explicit settings when comparing against a reference implementation.

## Replicating historical results

Octave builds can decode the same image differently. In particular, a GraphicsMagick
warning about a 16-bit-per-pixel limit can lead to small differences sufficient to
fail exact comparisons. Compare decoded pixels before changing expected scores.

## Does the package use WASM?

No. An opt-in WASM implementation was measured and removed because it did not
provide a meaningful speedup. A Go executable was also slower end to end and is
not included. The optimized JavaScript implementation stays synchronous and has
no runtime dependencies. See [Performance](https://github.com/obartra/ssim/wiki/Performance).

## Why does version 4 reject a small image?

The sliding-window algorithms need an effective image at least as large as their
window after downsampling. Lower `windowSize`, avoid downsampling when appropriate,
or select an algorithm suited to partial windows. Bezkrovny continues to support
1x1 images. The fast implementation rounds even window sizes up to the next odd
kernel size. Version 4 reports a RangeError instead of propagating an empty/invalid map.
