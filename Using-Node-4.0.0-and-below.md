# Node < 4.0.0

If you are running an old version of Node without [Promise support](http://node.green/#Promise) you will need to polyfill it. Integration tests use [babel](https://babeljs.io) + [core-js](https://github.com/zloirock/core-js) for that reason.

You can install both packages with:

```shell
npm install core-js ssim.js
```

A sample program using them could look like:

```javascript
require('core-js/es6/promise');
var ssim = require('ssim.js');

function successSSIM(out) {
  console.log('SSIM: ' + out.mssim + ' (generated in: ' + out.performance + 'ms)');
}

function errorSSIM(msg) {
  console.error('Error generating SSIM' + err);
}

ssim('./img1.jpg', './img2.jpg')
	.then(successSSIM)
	.catch(errorSSIM);
```
