# High-Level Architecture

## Test Agents
A test agent is represented by an AWS Lambda that comprises a [headless Chrome](https://chromium.googlesource.com/chromium/src/+/master/headless) instance which provides the interface in which to carry out the required test.

### Outstanding issues
1. Headless