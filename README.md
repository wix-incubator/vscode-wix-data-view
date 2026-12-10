# Wix Data Viewer

This extension lets you view the structure of a Wix site database, as well as run queries against it.

![Wix Data View screenshot](docs/screenshot1.png)

## Configuration

The extension will auto-configure if:
* Wix CLI is installed on the system
* plugin is running in online IDE hosted by Wix

Alternatively, it's possible to manually configure the IDE:
1. Open configuration panel
2. Enter your API Key
3. Enter Site ID

You can open the configuration screen by clicking the gear icon above the collection tree.

![Configure Wix Data View](docs/configuration.png)

Go to your Wix Account Settings and choose API Keys in the left panel.

![API Keys](docs/api-keys.png)

Click Generate API Key and select the following permissions:
* Get Sites List
* Wix Data (from All site permissions section)

Click Generate Key. Use the key in the configuration.

Next, go to the dashboard of a site you want to connect to.

The URL should look similar to:
> https://manage.wix.com/dashboard/ff1e47ad-6562-40cc-9284-07901522f0e1/home

You can copy the Site ID from the URL. In this example the Site ID is ff1e47ad-6562-40cc-9284-07901522f0e1.

## Usage

The Plugin allows calling some of Wix Data APIs. The following APIs are supported:
* [Wix Data Items](https://dev.wix.com/docs/velo/api-reference/wix-data/introduction)
* [Collections](https://dev.wix.com/docs/sdk/backend-modules/data/collections/introduction)
* [Indexes](https://dev.wix.com/docs/sdk/backend-modules/data/indexes/introduction)
* [Backups](https://dev.wix.com/docs/api-reference/business-solutions/cms/operations/backups/introduction)
* [Data Movement Jobs](https://dev.wix.com/docs/api-reference/business-solutions/cms/operations/data-movement-jobs/introduction)

It will run queries like:

```javascript
wixData.query("Items").find()
```

```javascript
collections.listDataCollections()
```

```javascript
indexes.listIndexes('Items')
```

```javascript
backups.listBackups()
```

```javascript
movementJobs.queryJobs({})
```

To run the query, execute 'Wix Data: Write Query' command. This opens the query editor. Execute the query by clicking the triangle icon.

![Run Query](/docs/run-query.png)

## Building and releasing

Use Node.js 22 and Yarn 1.22.22. Install dependencies with
`yarn install --frozen-lockfile`, then run
`NODE_OPTIONS=--no-experimental-strip-types yarn test` (on headless Linux,
prefix the test command with `xvfb-run -a`). Disabling Node's built-in TypeScript
stripping lets the existing `ts-node` test hook handle TypeScript files.
`yarn compile` builds the development bundles;
`yarn package` builds the production bundles but does not create a VSIX.

The **Release VSIX** GitHub Actions workflow validates the extension, packages
it with a pinned version of `@vscode/vsce`, and publishes a GitHub release with
the VSIX and `SHA256SUMS`. It uses the repository's `GITHUB_TOKEN`; no Marketplace
credentials or GCS bucket are needed. GitHub Actions must be enabled and allowed
to grant the publishing job `contents: write`.

For a new release, update `package.json` and `CHANGELOG.md`, merge the changes,
and push a matching version tag, for example `v0.1.1`. The workflow requires the
tag to match the package version and refuses to replace an existing release.

To recover an existing version without moving its tag, run **Release VSIX**
manually from the default branch and enter the existing tag. For `v0.1.0`, the
tag resolves to `5a951800afb0d9bade6c27ffdc480535d2fb558d`. The workflow builds
that tagged source, rather than the workflow branch's extension code. Historical
lockfiles are adjusted only to download from public npm instead of Wix's mirror;
dependency versions and integrity hashes are preserved.

After the recovery release is published, its direct download URL will be:

```text
https://github.com/wix-incubator/vscode-wix-data-view/releases/download/v0.1.0/vscode-wix-data-view-0.1.0.vsix
```

Before updating the Studio Two extension registry, verify an unauthenticated
download from the IDE's installation environment (including redirects), check
the checksum, and smoke-test installation, the collection tree, and query
execution in Studio Two. Pin the registry URL to a specific release version.
A recovery build is not guaranteed to match the lost GCS package byte for byte.
