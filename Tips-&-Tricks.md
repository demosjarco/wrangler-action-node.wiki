TODO

# Performance

# Setup

* While all the examples utilize `actions/setup-node`, it is not needed to run. This tool automatically has an internal [`node16`](https://docs.github.com/en/actions/creating-actions/metadata-syntax-for-github-actions#runsusing-for-javascript-actions) runtime to be able to complete its tasks.
* As of December 10, 2021 [GitHub](https://github.blog/changelog/2021-12-10-github-actions-github-hosted-runners-now-run-node-js-16-by-default/) uses Node.js 16 by default on their runners. However it is still good practice to use it in order to get the latest patches or a different major version all together.