Validation has been done against Matlab script results using the [IVC](http://www2.irccyn.ec-nantes.fr/ivcdb/) and [LIVE](http://live.ece.utexas.edu/research/quality) databases compared with the javascript implementation.

They match the original results exactly when run in [Octave](https://www.gnu.org/software/octave/).

Note that the original Matlab scripts published by Wang et al., 2004 generate slightly different results than the ones they published (~1%). There are several potential sources for these discrepancies:
- Octave / Matlab implementation differences
- Usage of unreported non default values in the original study, like using a different downsizing factor by taking into account the specific distance between subjects and images.
- LIVE results are validated against the "Release 2" dataset which is more complete but computes [MOS](https://en.wikipedia.org/wiki/Mean_opinion_score) scores slightly differently. The original study used "Release 1" since it was the only one available at the time.

Thus, this project focuses on the exact reproduction of the Matlab scripts results in the JS implementation. That being said, differences between reported and computed results don't seem significant. The following plots illustrate both cases:

| Reported Results                                     | Computed Results                                     |
| ---------------------------------------------------- | ---------------------------------------------------- |
| ![](https://github.com/obartra/ssim/blob/master/generate/reported_results.png)                  | ![](https://github.com/obartra/ssim/blob/master//generate/computed_results.png)                  |
| correlation: 0.828, root-mean-square-error: 68.752 | correlation: 0.821, root-mean-square-error: 68.752 |

You can find more information on how these graphs where generated [here](https://github.com/obartra/ssim/blob/master/generate/README.md).
