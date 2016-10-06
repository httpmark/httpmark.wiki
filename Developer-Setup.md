# Steps

## UI Application
```bash
# Create the Node HMR bundle
npm run dev:server-start

# Run the Node bundle - in a separate process
node out/bundle.js

# Create the browser HMR bundle - in a separate process
npm run dev:browser-start
```

## Test Agent
### Deploy Infrastructure
**You don't need to perform this step unless you need test the integration between application UI and test agent**

1. [Run it](https://github.com/jameshopkins/webapptest/wiki/Developer-Setup/_edit#run-the-ui-application)
2. [Deploy the AWS infrastructure](https://github.com/jameshopkins/webapptest/wiki/Developer-Setup/_edit#run-the-ui-application) You don't need this step unless you're making changes to the 
