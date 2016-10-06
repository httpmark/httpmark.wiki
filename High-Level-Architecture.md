# Application (Master)
## Specification


## Responsibilities
- Providing the UI in which to carry out the tests from.

# Test Agent (Slave)
## Specification
A test agent is a short-lived ECS container whose TTL is the duration of the test run. It is based on Ubuntu with Chromium and [XVFB](https://www.x.org/archive/X11R7.6/doc/man/man1/Xvfb.1.xhtml) which provides headless processing.

Chromium is started up with a custom Chrome extension running. The extension is responsible for returning the relevant metrics based upon the test run configuration.

### Extension Process
1. A [background page](https://developer.chrome.com/extensions/background_pages) retrieves the test run configuration from an internal endpoint.
2. The background page then does shit with navigation and the like
3. A [content script](https://developer.chrome.com/extensions/content_scripts) feeds in-page metrics back to the [background page](https://developer.chrome.com/extensions/background_pages) through [message passing](https://developer.chrome.com/extensions/messaging).
4. The background page then POSTs the metrics back to another local endpoint.
5. `process.exit()` is invoked to terminate the running container.

## Responsibilities
- Orchestrating the test run configuration passed into it from the [UI application](https://github.com/jameshopkins/webapptest/wiki/High-Level-Architecture/_edit#application-master)
- Establishing a TCP connection back to the UI application to provide a stream in which to provide metrics.

## Test Agents
A test agent is represented by an AWS ECS container [headless Chrome](https://chromium.googlesource.com/chromium/src/+/master/headless) instance which provides the interface in which to carry out the required test.
