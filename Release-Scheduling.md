High level plan for releases and versioning. As Foxhound is mainly used together with Playwright automation framework, new releases are done to coincide with releases of Playwright.

# Release History
This table keeps track of past, present and planned releases of Foxhound, together with the corresponding Firefox and Playwright versions.

| Foxhound Version | Status | Firefox Commit | Playwright Version | Issue | PR |
| --- | --- | --- | --- | --- | --- |
| v140.0 | Planned | [361373160356d92cb5cd4d67783a3806c776ee78](https://github.com/SAP/project-foxhound/commit/361373160356d92cb5cd4d67783a3806c776ee78) | [1.56](https://github.com/microsoft/playwright/tree/release-1.56) | [319](https://github.com/SAP/project-foxhound/issues/272) | [353](https://github.com/SAP/project-foxhound/pull/353) |
| v137.0 | Merged | [4764531b2bb14867dde520d74f6a3c88690e0751](https://github.com/SAP/project-foxhound/commit/4764531b2bb14867dde520d74f6a3c88690e0751) | [1.51](https://github.com/microsoft/playwright/tree/release-1.51) | [272](https://github.com/SAP/project-foxhound/issues/272) | [TBD](https://github.com/SAP/project-foxhound/pull/) |
| v130.0 | [Released](https://github.com/SAP/project-foxhound/releases/tag/v130.0) | [bc78b98043438d8ee2727a483b6e10dedfda883f](https://github.com/SAP/project-foxhound/commit/bc78b98043438d8ee2727a483b6e10dedfda883f) | [1.49](https://github.com/microsoft/playwright/tree/release-1.49) | [252](https://github.com/SAP/project-foxhound/issues/252) | [288](https://github.com/SAP/project-foxhound/pull/288) |
| [v128.0](https://github.com/SAP/project-foxhound/releases/tag/v128.0) | Released | [cf0397e3ba298868fdca53f894da5b0d239dc09e](https://github.com/SAP/project-foxhound/commit/cf0397e3ba298868fdca53f894da5b0d239dc09e) | [1.48](https://github.com/microsoft/playwright/tree/release-1.48) | [251](https://github.com/SAP/project-foxhound/issues/251) | [262](https://github.com/SAP/project-foxhound/pull/262) |
| [v126.0](https://github.com/SAP/project-foxhound/releases/tag/v126.0) | Released | [4c9a3f8e2db68ae0a8fcf6bbf0574e3c0549ff49](https://github.com/SAP/project-foxhound/commit/4c9a3f8e2db68ae0a8fcf6bbf0574e3c0549ff49) | [1.47](https://github.com/microsoft/playwright/tree/release-1.47) | [223](https://github.com/SAP/project-foxhound/issues/223) | [244](https://github.com/SAP/project-foxhound/pull/244) |
| [v125.0.1](https://github.com/SAP/project-foxhound/releases/tag/v125.0) | Released | [bd7e0ac24a6fb1cddde3e45ea191b7abcc90cf56](https://github.com/SAP/project-foxhound/commit/bd7e0ac24a6fb1cddde3e45ea191b7abcc90cf56) | [1.46](https://github.com/microsoft/playwright/tree/release-1.46) | [221](https://github.com/SAP/project-foxhound/issues/221) | [224](https://github.com/SAP/project-foxhound/pull/224) |
| [v123.0](https://github.com/SAP/project-foxhound/releases/tag/v123.0) | Released | [f8704c84a751716bad093b9bdc482db53fe5b3ea](https://github.com/SAP/project-foxhound/commit/f8704c84a751716bad093b9bdc482db53fe5b3ea) | [1.44](https://github.com/microsoft/playwright/tree/release-1.44) | - | [210](https://github.com/SAP/project-foxhound/pull/210) |

# Release Steps
Foxhound development is done on top of the current Playwright patch (in other words Foxhound will always be one release behind Playwright).
Performing the release means tagging the release (of Playwright n-1) and then updating the Firefox code to the next version.

## Tag Release

 - Check the current version of Firefox which Foxhound is based on and create a new Github release with the Firefox version as a tag.
 - Add the Playwright version, and the Git hash of the Firefox baseline commit. This can be found in the Playwright repo: e.g. https://github.com/microsoft/playwright/blob/release-1.40/browser_patches/firefox/UPSTREAM_CONFIG.sh
 - Add any other release features related to tainting.
 - Create the release

## Update to latest Playwright Release tool

Now comes the fun part - updating and merging from Firefox upstream.

 - Find out which Firefox hash is used in the next Playwright release (from e.g. https://github.com/microsoft/playwright/blob/release-1.40/browser_patches/firefox/UPSTREAM_CONFIG.sh)
 - In a local checkout, switch to the ````firefox-release``` branch (https://github.com/SAP/project-foxhound/tree/firefox-release)
 - Pull the corresponding hash commit from the Firefox release branch (https://github.com/mozilla/gecko-dev/tree/release) and push to the Foxhound release branch
 - Switch to the Foxhound main branch
 - Merge the specific commit to main
 - Fix merge conflicts, compile issues and runtime crashes
 - Update the [.PLAYWRIGHT_VERSION](https://github.com/SAP/project-foxhound/blob/main/.PLAYWRIGHT_VERSION) file

## Create Pull Request
Once running, create a pull request to merge to the new version.

## Develop Foxhound specific Features
Add any new features on top of this new baseline.
