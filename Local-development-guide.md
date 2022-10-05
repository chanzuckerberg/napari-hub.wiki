## Frontend

### Setup Node.js

We use Node.js and various packages on NPM for building napari hub. For
package management, we use [yarn](https://classic.yarnpkg.com/en/).

It's recommended you use NVM so you don't have to manage multiple Node.js versions yourself:

* Bash: [nvm](https://github.com/nvm-sh/nvm)
* Fish: [nvm.fish](https://github.com/jorgebucaran/nvm.fish)
* Zsh: [zsh-nvm](https://github.com/lukechilds/zsh-nvm)

When you have NVM setup, run the following commands:


```
# Installs Node.js version defined in `.nvmrc`
nvm install

# Uses project defined Node.js version
nvm use

# Install yarn globally
npm -g install yarn

# Install project dependencies
yarn install
```

### Setup Secrets

#### GitHub Token

The frontend authenticates as a GitHub OAuth app to allow an increase of the API rate limit. For development, you'll need to create an OAuth app on your personal account:

1. [Create a new OAuth app](https://github.com/settings/applications/new)

* a) **Application name**: Can be whatever you want (example: `napari hub dev`)
* b) **Homepage URL**: [http://localhost:8080](http://localhost:8080/)
* c) **Application description**: Leave empty
* d) **Authorization callback URL**: [http://localhost:8080](http://localhost:8080/)

1. Copy `.env.example` to `.env`.
2. Change `GITHUB_CLIENT_ID` to the actual GitHub client ID.
3. Change `GITHUB_CLIENT_SECRET` to the actual GitHub client secret.

### Start Development Mode

To start the frontend in [development mode](./docs/tooling#development-mode),
run the following command:

```
yarn dev
```

Any changes to the code will [fast refersh](https://nextjs.org/docs/basic-features/fast-refresh) the browser UI. When running this command 

### Tests

The frontend currently has 4 types of testing:

1. Unit tests
2. Integration tests:
3. Snapshot tests
4. E2E tests

#### Unit Tests / Integration Tests

Unit and integration tests are treated the same, the only difference is the semantics of the test. Unit tests test individual units of code in isolation, while integration tests test multiple units working together. To run unit / integration tests, use the command:

```
yarn test
```

Watch mode is a subcommand that re-runs tests that are updated so that you only 

```
yarn test:watch
```

It’s also possible to target specific tests by specifying a pattern to match the filename:

```
yarn test Accordion      # Test any components that start with Accordion
yarn test src/components # Test all components
yarn test:watch utils/   # Test all utils in watch mode
```

#### Snapshot Tests

Snapshot tests are used for comparing the HTML structure of a component to a prior snapshot. Snapshot tests are automatically run when running unit / integration tests, so running `yarn test` should be sufficient.

If you create a new component or update the UI, you’ll need to update the old snapshots. Otherwise, the tests will never pass because the snapshots are always different:

```
yarn test:update
```

#### E2E Tests

E2E tests are used for testing the UI against a mock server with fixture data. This allows us to test the UI in a browser environment similar to what we would see in production. To run the E2E tests, use the `yarn e2e` command. This is similar to `yarn test`, so all the same variations of the command above also work for E2E tests:

```
yarn e2e # Run E2E tests
yarn 
```

E2E tests will run for multiple screens since features may behave differently depending on the screen size. Sometimes you want to check the results of a test for a specific screen, so you can target testing a screen using the `SCREEN` environment variable:

```
SCREEN=300 yarn e2e
```

Right now we only test on a subset of screens to speed up E2E testing. Specifically, we focus on screen sizes that represent mobile, table, and desktop devices:

* 300px
* 600px
* 875px
* 1150px
* 1425px

Sometimes you may want to debug the code running an E2E test. To do this, you can use the [PWDEBUG](https://playwright.dev/docs/debug) environment variable to open up the Playwright inspector so you can place breakpoints and inspect variables:

```
PWDEBUG=1 yarn e2e
```



## Backend

### Development Setup

#### **Step 1**

The first step is to ensure `brew` is installed on your laptop: https://docs.brew.sh/Installation.

After ensuring that `brew` has been installed successfully, run the below commands to set up napari hub environment:

```
brew install chamber     # [install chamber](*https://github.com/segmentio/chamber*)
brew install happy       # [install happy](*https://github.com/chanzuckerberg/happy*)
```

#### **Step 2**

The second step is to ensure the IDE is using a virtual environment:

```
mkdir [directory for virtual environment]
cd [directory for virtual environment]
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install [any package you want to install in your virtual environment]
```

You should be able to configure your Python interpreter in the IDE to this directory for virtual environment now.

#### **_Note_**

* It may be a good idea to update this document in `January 2023`, so that everything aligns with the current changes.
* A general suggestion is to install only the necessary packages in a particular virtual environment for a particular feature, as it may be easier for the engineer to pinpoint the errors, as often times there are cases in which the installed packages have dependency issues. Moreover, the version of Python that the engineer uses can also be the source of errors in some cases.
* `DEV_ENV.md` and `REMOTE_DEV.md` are deprecated and no longer being maintained.
* It may be worthwhile to check out https://github.com/cfpb/consumerfinance.gov/blob/main/.env_SAMPLE for more information on how to store environment variables in a file locally.

#### **Step 3**

The third step is to ensure `awscli` is configured and set up properly:

Configure `awscli` for `sci-imaging` profile: https://czi.atlassian.net/wiki/spaces/DC/pages/343474541/Accessing+AWS

```
brew upgrade awscli      # make sure the latest version of awscli is installed:
aws --version            # if you are not sure of the current version
```

Run the following command to install prerequisites:

```
pip install -r .happy/requirements.txt
```

### Local Development

Make sure that you are in the `napari-hub/backend` directory and in a virtual environment (see **Development Setup -Step 2** for more information on how to set up your virtual environment in the IDE).

When you run the command:

```
python -m api.app
```

You may encounter `ModuleNotFoundError: No module named [module]`. 

Run the command for each instance of `ModuleNotFoundError`:

```
pip install [module]
```

#### **_Note_**

When you encounter `ModuleNotFoundError: No module named 'yaml'`, run the command:

```
pip install pyyaml
```

instead of 

```
pip install yaml
```

After resolving all instances of `ModuleNotFoundError,` run the command `python -m api.app` again.

When you see the following output, that means you are all set up for local development!

```
 * Serving Flask app 'app'
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deployment. 
 Use a production WSGI server instead.
 * Running on http://127.0.0.1:12345 (http://127.0.0.1:12345/)
```

Open `Google Chome` and go to `http://127.0.0.1:12345`

You should see the below content at the above url:
[Image: Screen Shot 2022-09-30 at 3.12.43 PM.png]For any feature that you develop locally, you can now leverage this local development process to validate that the feature is functioning correctly. This process is especially useful, as sometimes the `GitHub Actions` either take a long time (more than 10 minutes) to complete their runs, or they simply fail due to the flakiness of the current infrastructure system for development branches. 

As a result, engineers can iterate on features more quickly by following the local development process, and troubleshoot for errors more easily without the issues of external dependencies. Once you feel like the pr is in a good state, then you can proceed onto the next stages of the development process.  

### Tests

Prior to running unit tests, you should install `pytest` by running the below command into your napari hub environment. As a general note, all of the packages that are installed should be in the virtual environment of your IDE:

```
pip install pytest
```

The `backend` and `plugins` directories both contain unit tests that can be run with the below commands. In general, for cases in which the tests rely on the responses of the API or external data (AWS, Snowflake, etc), we rely on mocked objects to avoid external dependencies. 

```
python -m pytest [backend/file_path]
python -m pytest [plugins/file_path]
```

## Running frontend + backend E2E

To connect the frontend to the local backend, you can use the `API_URL` to point to the localhost URL of the backend:

```
MOCK_SERVER=false API_URL=http://localhost:12345 yarn dev
```