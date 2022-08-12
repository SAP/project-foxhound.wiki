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

For more help debugging Foxhound builds, see the [Firefox documentation](https://firefox-source-docs.mozilla.org/setup/index.html).

## Package
Finally, add some Playwright specific options and create a zip file:

```
bash archive.sh foxhound-playwright.zip
```
This zip file can be unpacked and used as a path for playwright options:

```JavaScript
const { firefox } = require('playwright');  // Or 'firefox' or 'webkit'.

options = {
    executablePath: "path/to/unpacked/zip",
};

const browser = await firefox.launch(options);

...
```
Enjoy!




