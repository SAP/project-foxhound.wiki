Welcome to the project Foxhound Wiki!

This page provides a rough guideline on how the pages are meant to be used.

## Building Foxhound

The general guide to build Foxhound, potentially with support for browser automation via [Playwright](https://playwright.dev/), is available under [Building Foxhound](https://github.com/SAP/project-foxhound/wiki/Building-Foxhound-(with-playwright-integration)).

If you want to build Foxhound manually, for example, to use it under Windows or to debug build failures, we provide some guides at [Building Manually](https://github.com/SAP/project-foxhound/wiki/Building-Manually).

## Using Foxhound

You can either use Foxhound interactively, e.g., by using or writing an extension to display taint flows, or via a browser automation framework such as Playwright.

General information on the direct usage is provided under [Observing Taint Flows](https://github.com/SAP/project-foxhound/wiki/Observing-Taint-Flows). If you want to test Foxhound, we recommend starting out with [an existing integration](https://github.com/SAP/project-foxhound/wiki/Visualizing-Taint-Flows). For example, to get started with Playwright, please check out [Playwright Integration](https://github.com/SAP/project-foxhound/wiki/Playwright-Integration).

A list of available taint sources and sinks is provided under [Source and Sink Listings](https://github.com/SAP/project-foxhound/wiki/Source-and-Sink-Listings).

## Hall of Fame

Foxhound is used in both industrial settings and academia. We collect publications that successfully used Foxhound under [Publications](https://github.com/SAP/project-foxhound/wiki/Publications). If your work builds on Foxhound and has been published, please open an issue so we can include it! :)

## Hacking on Foxhound

Foxhound is open source, and we are happy to accept external contributions. As the code base is very large and getting started is somewhat challenging, we also provide some advice on how to start hacking and debugging Foxhound.

### Adding Test Cases
A simple way to contribute is to add test cases for issues you found with Foxhound. This enables us to reproduce them and, hopefully, fix them. This is done via Mochi Tests.
- [Adding Mochi tests](https://github.com/SAP/project-foxhound/wiki/Adding-Mochi-Tests)

### Developing
- [Different String Types Used in Firefox](https://github.com/SAP/project-foxhound/wiki/Firefox-String-Type)
- [How the Garbage Collector Works](https://github.com/SAP/project-foxhound/wiki/Garbage-Collection-in-Spidermonkey)

### Debugging
- [Dealing with Errors related to Rust Bindings](https://github.com/SAP/project-foxhound/wiki/Rust-Errors-due-to-invalid-Bindings-during-Foxhound-Compilation)
- [Support to understand how SpiderMonkey processes JavaScript code](https://github.com/SAP/project-foxhound/wiki/Spidermonkey-Debugging-and-Understanding)
- [How to Debug Memory Leaks](https://github.com/SAP/project-foxhound/wiki/Memory-Leak-Debugging)
- [How to enable and analyze Crashes via Crash Dumps](https://github.com/SAP/project-foxhound/wiki/Debugging-Crash-Dumps)

### Release Process

We aim to keep Foxhound in line with the newest version of Firefox, which Playwright supports. So, there are some rough guides on how to pull in changes from upstream Firefox.

- [Updating from upstream Firefox](https://github.com/SAP/project-foxhound/wiki/Updating-from-upstream-Firefox)
- [Release process and plan of Foxhound](https://github.com/SAP/project-foxhound/wiki/Release-Scheduling)




