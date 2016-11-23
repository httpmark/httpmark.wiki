![](https://s3-eu-west-1.amazonaws.com/webapptest-2/WebAppTest-architecture.png)

# Application (Master)
## Specification


## Responsibilities
- Providing the UI in which to carry out the tests from.

# Test Agent (Slave)
## Specification
A test agent is a short-lived ECS container whose TTL is the duration of the test run. It is based on Alpine Linux with Chromium and [XVFB](https://www.x.org/archive/X11R7.6/doc/man/man1/Xvfb.1.xhtml) which provides headless processing.

Chromium is started up with a custom Chrome extension running. The extension is responsible for returning the relevant metrics based upon the test run configuration.

### Chrome Extension Process
[Details](https://github.com/jameshopkins/webapptest/blob/master/agent/chrome-extension/README.md)

## Responsibilities
- Orchestrating the test run configuration passed into it from the [UI application](https://github.com/jameshopkins/webapptest/wiki/High-Level-Architecture/_edit#application-master)
- Establishing a TCP connection back to the UI application to provide a stream in which to provide metrics.