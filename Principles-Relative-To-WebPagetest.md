## Reduce Invocation Latency Of Test Agent AMI Creation
The process of the server dynamically spinning up a test agent instance takes ~15mins which is unacceptable. The initial setup includes installing browsers (even those that aren't needed within the scope of the test) and WPTDriver.

## Reduce Subsequent Feedback Loop
Whilst the aforementioned step is being performed, there is no visual feedback to the user. We should implement real-time progress of test agent setup (and test run) by providing a stdout-style interface as well as streaming of the RDP client to the server.

