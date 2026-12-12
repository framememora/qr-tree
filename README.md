# qr-tree

A Christmas tree that is secretly a QR code. Type a message or link and a voxel tree grows from it. From the side it's a snowy pine with lights, ornaments and presents. Look straight down and the tops of the tree line up into a scannable QR code.

Built with [Three.js](https://threejs.org/) and no 3D model files: the tree, star, presents and snow are all generated in code.

## How it works

- The message is encoded as a QR code (error correction level H) with [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator).
- Each QR module becomes a column of cubes. Column heights follow a tiered cone, so together they form the tree.
- The top cube of each column carries the code: dark pine for dark modules, snow for light ones. The three finder squares are red with navy centres.
- Ornaments and lights hang on the exposed sides of the steps. Each is coloured to match the module it overhangs, so it doesn't change how the code reads from above.
- "Look from above" raises the camera while zooming in from far away (a dolly zoom). The view ends up almost orthographic, so the tall centre of the tree doesn't bulge and distort the code. The star, snow and shadows fade out, and the code turns square to the screen.

## Run it

It's a single `index.html` with no build step. Open it in a browser, or serve the folder:

```sh
npx serve .
```

Three.js r128 and qrcode-generator 1.4.4 load from cdnjs.

## Controls

- Type up to about 80 characters and press **Grow tree**, or pick a preset.
- Drag to spin the tree and tilt the camera. Drag up, or press **Look from above**, to see the code.
- Scan the screen with a phone camera once the view has settled.

If the browser is set to reduce motion, the tree appears without the growing animation and doesn't spin on its own.
