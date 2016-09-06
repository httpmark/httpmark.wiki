## Test Agents
A test agent is represented by an AWS Lambda that comprises a [headless Chrome](https://chromium.googlesource.com/chromium/src/+/master/headless) instance which provides the interface in which to carry out the required test.

### Questions
1. Seems like the only bindings interface into DevTools is a [C++ API](https://groups.google.com/a/chromium.org/forum/#!topic/headless-dev/9g4yNVAVVVg). Does this offer the capability to export HAR files, and other metrics from the Network?

## Communication Between Application Server And Test Agents
The application incorporates a TCP server, which the Lambdas each call back to and connect to via a socket.

### Questions
1. Given tests will be session based for the time being, how do we ensure that test run streams outside that sessions aren't leaked and broadcast to a wider audience. Look at multi-casting?

## In-browser Test Feedback
A WebSocket is established between the application and browser.