![](https://s3-eu-west-1.amazonaws.com/webapptest-2/WebAppTest-architecture.png?X-Amz-Date=20161114T205824Z&X-Amz-Expires=300&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Signature=171084252c64986a8bc1f433a49601653dea13c91e48bd28bfb004e9402a609b&X-Amz-Credential=ASIAJYCH6FEN4V4NNARQ/20161114/eu-west-1/s3/aws4_request&X-Amz-SignedHeaders=Host&x-amz-security-token=FQoDYXdzEMb//////////wEaDP/QS5DHtpjPP1CaMiL6ATjsqnu5IUBEV/q9tSpUuUEancMuT3wZN1Y%2BgKdCeigCtz0/HmCNOfg0SHARzshA7pEhu9PCmJwW7t87RNhOSdbjkHPVJeCZaXhaubrTtLt7irERkjhKN1OVnjMqmWNx77hpvDxUNX9U8xwHmK9ahoaHitem6LczWhddUSLZ9qHtAJaMcc9aOvkm3M8bXAn%2B4wGcS%2BgMdiNmSs0Tb3q9WorsrQgyS57Z8S3gAP50i35MWp954tBgFeG/vQ5IOG8i4Xe8BC8/Th7hQhPBFbBcJXt1MtWYhgrYqbJwv3vV5zzG5NigXH4h%2B4bHm9bsEjTgsHB0s8qEzCYUwfIojceowQU%3D)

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

## Responsibilities
- Orchestrating the test run configuration passed into it from the [UI application](https://github.com/jameshopkins/webapptest/wiki/High-Level-Architecture/_edit#application-master)
- Establishing a TCP connection back to the UI application to provide a stream in which to provide metrics.