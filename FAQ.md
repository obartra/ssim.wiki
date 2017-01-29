### Node GYP installation

This projects relies on [node-canvas](https://www.npmjs.com/package/canvas) which sometimes may be tricky to install. If you run into any issues make sure you follow all the installation steps for your platform [here](https://github.com/Automattic/node-canvas#installation) and [here](https://github.com/nodejs/node-gyp#installation).

### Replicating results

When using Octave to reproduce these results, depending on its installation, you may get slightly different results. If you get a warning message saying:

> warning: your version of GraphicsMagick limits images to 16 bits per pixel

Results may diverge, usually by less than 1*10^-3, but these small differences already enough for the tests to fail.

## Error 'Image given has not completed loading'

The error description is a bit misleading, most likely you are missing the jpeg library. See [here](https://stackoverflow.com/questions/24944987/node-canvas-resemble-js-error-image-given-has-not-completed-loading-at-load) for more info

## Compiling node-gyp using a specific visual studio version (windows)

The following links may be useful for debugging

- https://github.com/nodejs/node-gyp#command-options
- https://github.com/Automattic/node-canvas/issues/427#issuecomment-52613233