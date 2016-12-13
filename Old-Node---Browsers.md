## Node 4.0.0 and below

If you are running an old version of Node without [Promise support](http://node.green/#Promise) `ssim.js` will automatically polyfill it. This ensures `ssim.js` works out of the box on Node 0.12 and above.

Older versions of Node may work but are not tested.

## Browsers

Promises are also polyfilled for browsers that don't [support](http://caniuse.com/#feat=promises) them.

Because of `ssim.js` reliance on canvas you will need to add a [canvas polyfill](https://github.com/Modernizr/Modernizr/wiki/HTML5-Cross-Browser-Polyfills#canvas) when targeting a browser that doesn't [support](http://caniuse.com/#feat=canvas) it.

Note that browsers without canvas support are not tested.