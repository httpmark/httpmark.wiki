## Test Agents
### Reduce Invocation Latency Of Agent Creation
The process of the server dynamically spinning up a test agent instance takes ~15mins which is unacceptable. The initial setup includes installing browsers (even those that aren't needed within the scope of the test) and WPTDriver.

## Container-based Environments
Rather than relying on either AMIs or advocating manual server setup, both server and tests agents should be containerised.

## Reduce Subsequent Feedback Loop
Whilst the aforementioned step is being performed, there is no visual feedback to the user. We should implement real-time progress of test agent setup (and test run) by providing a stdout-style interface as well as streaming of the RDP client to the server.

## Implement Immutable Infrastructure
Apart from spinning up a pre-defined AMI, current WebPagetest documents advocate a manual server setup. For those who don't wish to use the SaaS, we should instead provide a consumable instance that can be deployed in an immutable fashion - i.e Terraform.

## Better Developer Experience
We should encourage active development of the platform. To aid this, the development tools should make the experience as painless as possible - i.e containerised development, HMR in both the client bundle and in Node.
* Reliance of unit tests over integration tests wherever possible.
* Linting
* Type checking