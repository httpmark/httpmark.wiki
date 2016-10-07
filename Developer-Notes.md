# Setup

## UI Application
```bash

cd app

# Create the Node HMR bundle
npm run dev:server-start

# Run the Node bundle - in a separate process
node out/bundle.js

# Create the browser HMR bundle - in a separate process
npm run dev:browser-start
```

## Test Agent
### Deploy Infrastructure

To allow for a collaborative environment on a single AWS account, [remote state](https://www.terraform.io/docs/state/remote/) is used.

```bash

cd agent

# You must ensure the follow environment variables are set:
#
# - AWS_ACCESS_KEY_ID: AWS access key ID
# - AWS_SECRET_ACCESS_KEY: AWS secret access key
# - TERRAFORM_STATE_S3_BUCKET_NAME: The name of an S3 bucket
# - TERRAFORM_STATE_S3_BUCKET_KEY: The path in the bucket in which Terraform should look for the remote state file

# View execution plan
bin/deploy.sh plan development

# Apply execution plan
bin/deploy.sh apply development
```

### Build The Docker Image
```bash
# Pull down the image from the ECR repo and create a local tag of it
agent/infrastructure/bin/build-image.sh development

# You can test that it has been built successfully by running
docker run -it webapptest_agent_development:latest
```