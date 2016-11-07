![](https://s3-eu-west-1.amazonaws.com/webapptest-2/WebAppTest-architecture.png?X-Amz-Date=20161107T195709Z&X-Amz-Expires=300&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Signature=ce7d8401a3fddacbecc7bef4e700512770a8552fc76ae861bbc55e5ae793de28&X-Amz-Credential=ASIAIJDEK5TKJCOSHAKQ/20161107/eu-west-1/s3/aws4_request&X-Amz-SignedHeaders=Host&x-amz-security-token=FQoDYXdzEB0aDMSjnH7ziEX4NB4F5SL%2BASbDTJFBd1SKvRSzzFz9E9xBYPzOEN3mSiNK7VWT2v6vRTNos7Clc4Avx851AFhUz460VhRauzcmM8crtTeFFvSCDakrI2/3h4/WzxEJk2AsGNhvVZ/0aSC7D2L5rsWuvK5sV%2BdG2v1ex9V9k93S5CvRRS4voigFCulU2n7nI7taZBYN5QWvHVcnBt61sgAkxM6JUIJa7OZR9GQksSFMaHN4O0O7JfJfOV8S9fLe2XdqCJ3s/G3a6GAw5ybM%2BTdE19bkJ3M8jC5ancBN6YFjX1Kdv9diCeZMR81b7UmtE0Mi0UqITtHW3U29XWF6AFDe50Mbrm4HmBCef8pyfF%2BUKL%2B3g8EF)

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