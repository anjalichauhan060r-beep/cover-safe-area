# Cover Safe Area

A small offline browser tool for checking vertical short-video covers before posting.

## Use
1. Download or clone this project and open `index.html` in a modern browser.
2. Choose a local picture. The tool displays its original dimensions and warns if its aspect ratio differs from 9:16.
3. Toggle the centered 4:5 and square crop guides, and check that faces and key text fit inside.
4. Download the marked 1080 × 1920 PNG if you want to review it elsewhere. The guides are burned into that PNG, so don't publish it as your final cover.

The preview center-crops the source image. Crop guides are illustrative, not guarantees of any platform's live crop behavior. Nothing is sent off-device. There are no dependencies or accounts needed.

## Test
With Node.js installed, run `node test.cjs` in this directory to check the core JavaScript and syntax. Browser UI behavior requires manual testing.
