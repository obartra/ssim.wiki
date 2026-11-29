# Results validation

These are historical results, not a new benchmark of the modernization branch.
For the current candidate's independent numerical regressions, compatibility checks,
browser tests, and supported research commands, see
[Validation](https://github.com/obartra/ssim/wiki/Validation) and
[Algorithms and equivalence](https://github.com/obartra/ssim/wiki/Algorithms).

Validation has been done against Matlab script results using the [IVC](http://www2.irccyn.ec-nantes.fr/ivcdb/) and [LIVE](http://live.ece.utexas.edu/research/quality) databases compared with the javascript implementation.

The historical validation targeted the original/reference algorithm using [Octave](https://www.gnu.org/software/octave/). This is not a claim that all implementations or default settings produce identical values. Record the algorithm, grayscale conversion, downsampling, decoder, and package version when reproducing a comparison.

Note that the original Matlab scripts published by Wang et al., 2004 generate slightly different results than the ones they published (~1%). There are several potential sources for these discrepancies:

- Octave / Matlab implementation differences
- Usage of unreported non default values in the original study, like using a different downsizing factor by taking into account the specific distance between subjects and images.
- LIVE results are validated against the "Release 2" dataset which is more complete but computes [MOS](https://en.wikipedia.org/wiki/Mean_opinion_score) scores slightly differently. The original study used "Release 1" since it was the only one available at the time.

Thus, this project focuses on the exact reproduction of the Matlab scripts results in the JS implementation. That being said, differences between reported and computed results don't seem significant. The following plots illustrate both cases:

| Reported Results                                                               | Computed Results                                                               |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| ![](https://raw.githubusercontent.com/obartra/ssim/master/generate/reported_results.png) | ![](https://raw.githubusercontent.com/obartra/ssim/master/generate/computed_results.png) |
| correlation: 0.828, root-mean-square-error: 68.752                             | correlation: 0.821, root-mean-square-error: 68.752                             |

You can find more information on how these graphs were generated [here](https://github.com/obartra/ssim/blob/master/generate/README.md).

Bezkrovny's SSIM implementation is also available. The following graph shows how these different algorithms correlate with MOS for different kinds of distortions from the LIVE dataset Release 2:

| JPEG Results                                                                 | Gaussian Blur                                                                      |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| ![](https://raw.githubusercontent.com/obartra/ssim/master/generate/bezkrovny/jpeg.png) | ![](https://raw.githubusercontent.com/obartra/ssim/master/generate/bezkrovny/gblur.png)      |
| White Noise                                                                  | Fast Fading                                                                        |
| ![](https://raw.githubusercontent.com/obartra/ssim/master/generate/bezkrovny/wn.png)   | ![](https://raw.githubusercontent.com/obartra/ssim/master/generate/bezkrovny/fastfading.png) |

Additional information on this graph and how to replicate it is available [here](https://github.com/obartra/ssim/blob/master/generate/bezkrovny/README.md).
