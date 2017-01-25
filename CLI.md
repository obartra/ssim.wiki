A CLI tool is provided with `ssim.js`. If you install the package globally (`npm i -g ssim.js`) it will be available at your path as `ssim`. Otherwise it will be available at `./node_modules/.bin/ssim`.

You can see all the different options with:

```shell
ssim --help
```

Which would log something like:

```shell
$ ./node_modules/.bin/ssim --help
Usage: ssim img1 img2 [options]

Options:
  --help           Show help                                                               [boolean]
  --version        Show version number                                                     [boolean]
  -t, --threshold  exit 0 if mssim >= threshold, exit 1 otherwise                           [number]
  -a, --algorithm  SSIM algorithm to use: fast/original/bezkrovny                  [default: "fast"]
  -q, --quiet      Prints only the mean ssim value                                  [default: false]

Examples:
  ssim img1.png img2.png
  ssim img1.png img2.png --quiet
  ssim img1.png img2.png --threshold 0.95
  ssim img1.png img2.png --algorithm bezkrovny
  ssim https://url.jpg https://url2.jpg

For more information, check the wiki at https://github.com/obartra/ssim/wiki/CLI

```

The `threshold` option is meant to provide an easy way to recursively optimize images from a shell script. For instance, if we want to compress images an image until it's above the `0.97` threshold we could do:

```bash
#!/bin/bash

compression=10

while true; do
  convert -quality ${compression}% $1 result.jpg
  node cli.js $1 result.jpg --threshold 0.97 --quiet
  if [ $? -eq 0 ]; then
    echo "Optimitzation complete at ${compression}"
    break
  else
    echo "Increasing compression to ${compression}"
    compression=$((compression+5));
  fi
done
```

In the example above the `--quiet` parameter suppresses logging entirely. When not using additional parameters the output would look as follows:

```bash
$ ./node_modules/.bin/ssim img1.jpg img2.jpg
SSIM: 0.9539 (221ms)
$ ./node_modules/.bin/ssim img1.jpg img2.jpg --quiet
0.9539
```


`algorithm` allows you to specify the SSIM implementation to use. 3 Options are available:

1. `original`: Is a direct port of the original Matlab scripts
2. `fast`: Is a mathematically equivalent but faster version of the original scripts
3. `bezkrovny`: Is a SSIM implementation that's significantly faster but doesn't match the original results