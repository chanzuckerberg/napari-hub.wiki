Napari Hub's backend acts as a conduit for accessing data specific to plugins on Napari. It supports the API endpoints required by the front end and other clients. It surfaces information on the plugins, categories, collections, metrics specific to the plugin, etc. We can find the endpoints currently supported by the napariHub backend [here](https://api.napari-hub.org/).


## Infrastructure Architecture Summary

We leverage serverless architecture to implement the backend service for the Napari Hub. The backend server runs on [Lambdas](https://aws.amazon.com/lambda/) in the AWS ecosystem. S3 is used to persist data rendered by the backend. Caching layers reduce the latency for user requests. The caching layers include caching of response using CloudFront and plugin metadata in S3.

### Architecture Diagram

https://lucid.app/lucidchart/1ad7e89e-7265-4a04-b37b-135e7a57432c/view

### Application Design Choices

As we leverage lambdas to serve the backend request, the application's startup needs to be fast. We do this by utilizing a lightweight framework that can start up quickly, and the [flask](https://flask.palletsprojects.com/) is a perfect candidate for this.


## Client calls

Currently, all the API calls the frontend client utilizes are GET methods routed to the backend through an API gateway. This call triggers the start of the flask application that renders the results for the requested path.


## Data Update Jobs

To reduce latency at request time, we pre-fetch data for plugins and pre-aggregate the metrics for the plugin. Data update jobs are run periodically in the background to keep those data up to date.

Currently, the Napari Hub does not support public  API calls for clients with POST methods. The POST calls are used exclusively to trigger data update workflows. So, we use API keys to authenticate all incoming POST requests to secure the data update workflows from being called without valid authorization.


### Implementation details of securing data update workflow

We need a shared secret between the workflow trigger (the caller) and the backend application (the callee) to secure the API calls.
The `random_uuid` from the `random` provider in terraform securely generates the API key at the time of deployment of the infrastructure. This secret is known only to the callers and callees, keeping it secure. It can also be manually updated if needed. 
In this case, the callee is a lambda, so the secret is passed to it as environment variables. In contrast, the event bridge's lambda invocation is the caller, so we format the call to include the API key header. 

Code changes to introduce the API key: https://github.com/chanzuckerberg/napari-hub/pull/718
 
### Developer Notes
When setting up new secure POST endpoints, the `X-API-Key` header with the valid API key value should be available to the endpoint's client. 

If that endpoint does not have to be secured, the authentication made in `@app.before_request` should be revised.