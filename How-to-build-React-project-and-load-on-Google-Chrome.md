0. Get [npm](https://nodejs.org/en/) and [Google Chrome](https://www.google.com/chrome/).
1. Clone the repository.
2. `npm i` to install dependencies specified in `package.json` (installed in `node_modules` directory)
3. `npm run build` (Besides bundling, files in the `public` directory gets copied to `build` directory).
4. Open `chrome://extensions/` on Google Chrome.
5. Turn on `Developer mode` on the top right and click `Load unpacked` on the top left.
6. Select `build` directory (which is created after 3) within `webmark` directory.