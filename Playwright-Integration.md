This page contains instructions for building the foxhound browser with browser automation support from Playwright.
[Playwright](https://github.com/microsoft/playwright) is a browser automation framework from Microsoft.

## Clone Playwright

First clone the playwright repository and checkout version v1.21.1:
```
git clone --branch v1.21.1 https://github.com/microsoft/playwright.git
```
Update the [UPSTREAM_CONFIG.sh](https://github.com/microsoft/playwright/blob/main/browser_patches/firefox/UPSTREAM_CONFIG.sh) file in ```browser_patches/firefox``` to point to the Foxhound Github:
```
REMOTE_URL="https://github.com/SAP/project-foxhound"
BASE_BRANCH="main"
BASE_REVISION="37f943b5a377a56a207e0083da3f5a15379dcf48"
```

## Checkout Foxhound
Checkout Foxhound and apply the playwright patches by running:
```
bash prepare_checkout.sh firefox
```
From the ```browser_patches``` directory of playwright. This will checkout Foxhound by default in ```~/firefox``` but can be changed by setting the ```FF_CHECKOUT_PATH``` environment variable. The git history should show the latest Foxhound history with an additional playwright commit.

## Build Foxhound
To build Foxhound, run
```
bash build.sh
```
from the ```browser_patches/firefox``` directory. This will take a while!

**Note**: The current version of Foxhound sometimes fails with an error about gkrust. This is caused by out-of-memory and can usually be solved by running build again.

For more help debugging Foxhound builds, see the [Firefox documentation](https://firefox-source-docs.mozilla.org/setup/index.html).

## Package
Finally, add some Playwright specific options and create a zip file:

```
bash archive.sh /path/to/foxhound-playwright.zip
```

## Running
This zip file can be unpacked and used as a path for playwright options.
For example, create a simple node project with the following ```package.json```:
```json
{
    "name": "playwright-foxhound",
    "version": "1.0.0",
    "description": "Testing playwright with foxhound",
    "main": "index.js",
    "scripts": {
	"go": "node index.js"
    },
    "author": "",
    "license": "ISC",    
    "dependencies": {
	"playwright": "1.21.1"
    }
}
```
And the following ```index.js```:
```JavaScript
const { firefox } = require('playwright');

(async () => {
    options = {
        // Path to unzipped files
        executablePath: "firefox/firefox",
    };

    console.log("Starting browser");
    const browser = await firefox.launch(options);
    console.log("Browser Version:", browser.version(), "connected:", browser.isConnected());
    const context = await browser.newContext();

    // Add hooks to extract taint information
    context.addInitScript(
        { content: "window.addEventListener('__taintreport', (r) => { __playwright_taint_report(r.detail); });"}
    );
    context.exposeBinding("__playwright_taint_report", async function (source, value) {
        console.log(value);
    });

    console.log("Loading new page");
    const page = await context.newPage();

    console.log("Navigating");
    await page.goto("https://domgo.at/cxss/example/1?payload=abcd&sp=x#12345");

    await browser.close();
})();
```
You can setup and run using:
```
npm install
npm run go
```
Which should produce the following output:
```
Starting browser
Browser Version: 98.0.2 connected: true
Loading new page
Navigating
{
  subframe: false,
  loc: 'https://domgo.at/cxss/example/1?payload=abcd&sp=x#12345',
  parentloc: 'https://domgo.at/cxss/example/1?payload=abcd&sp=x#12345',
  referrer: '',
  str: 'Welcome <b>12345</b>!!',
  sink: 'innerHTML',
  stack: {}
}
```

## Debugging
Playwright has a load of undocumented debug options, to use them, run:
```
DEBUG="pw:browser,pw:api,pw:proxy,pw:protocol,pw:error" npm run go
```
or for everything:
```
DEBUG="pw:*" npm run go
```




