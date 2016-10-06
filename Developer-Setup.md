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

```bash
cd agent

# 1. Build the Docker image
docker build -t test_agent .
```
