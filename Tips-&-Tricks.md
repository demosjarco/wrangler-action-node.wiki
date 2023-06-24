# Setup

* While all the examples utilize `actions/setup-node`, it is not needed to run. This tool automatically has an internal [`node16`](https://docs.github.com/en/actions/creating-actions/metadata-syntax-for-github-actions#runsusing-for-javascript-actions) runtime to be able to complete its tasks.
* As of December 10, 2021 [GitHub](https://github.blog/changelog/2021-12-10-github-actions-github-hosted-runners-now-run-node-js-16-by-default/) uses Node.js 16 by default on their runners. However it is still good practice to use it in order to get the latest patches or a different major version all together.

# Performance

1. Install wrangler as a dev dependency
    > ```pwsh
    > npm install --save-dev wrangler
    > ```
    > or
    > ```pwsh
    > yarn add --dev wrangler
    > ```
2. Make sure your lock file (`package-lock.json` or `yarn.lock`) is committed
3. Make sure [`cache`](https://github.com/actions/setup-node/blob/main/docs/advanced-usage.md#caching-packages-data) is set in `actions/setup-node`
    > ```yaml
    > ...
    > - uses: actions/setup-node@v3
    >   with:
    >     node-version: ...
    >     cache: npm
    > ...
    > ```
    > or
    > ```yaml
    > ...
    > - uses: actions/setup-node@v3
    >   with:
    >     node-version: ...
    >     cache: yarn
    > ...
    > ```
4. Install all your packages based on the lock file some point after `actions/setup-node` but before `demosjarco/wrangler-action-node`
    > ```pwsh
    > npm clean-install
    > ```
    > or
    > ```pwsh
    > yarn install --immutable
    > ```

    * don't put these commands on `preCommands` either

      > The reason is that `npm install --save-dev wrangler` (the initial command internally to the action) triggers network request to the rpm repo to get package details, then proceeds to install. If done after lock file install, it doesn't trigger network request and immediately returns success. Saves ~10 seconds.