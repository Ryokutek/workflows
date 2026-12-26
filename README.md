# workflows

Shared GitHub Actions workflows for the Ryokutek organization. A project says what to build and where it
goes; everything else is here, once.

| Workflow | For |
|----------|-----|
| `dotnet-app.yml` | A .NET project; needs no Dockerfile |
| `docker-app.yml` | Anything with a Dockerfile |

Both publish a container image to the private registry and, when `app` is given, ask the cluster to run it.
The inputs are documented at the top of each file.

## Use

`.github/workflows/release.yml` in the project:

```yaml
name: Release

on:
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write

jobs:
  release:
    uses: Ryokutek/workflows/.github/workflows/dotnet-app.yml@v1
    with:
      project: src/MyApp
      image: my-app
      version: "1.0"
      app: my-app
```

The project must first be registered in the infrastructure repository (its CI runbook), which gives it a
place in the registry and an AWS role. The role is named after the first part of the image name: `my-app` and
`my-app/web` both use the role of `my-app`. No secrets are stored in any project: a job logs in to AWS with a
short-lived token from GitHub, and everything else these workflows read is in the organization's Actions
variables.

**Images are tagged `<version>-<branch>`**, such as `1.0.57-develop`. The project chooses the first two numbers
(`version`), and the build counts the third.

**The same code is built once.** When a tested branch is merged unchanged, the release ships the very same
image under the same number: `1.0.57-develop` becomes `1.0.57-main`. To recognize unchanged code, every image
also carries a technical `tree-…` tag named after the exact files it was built from. So nothing about an environment may be baked into an image: test and
production differ only in their app files.

## Publish NuGet packages

`publish-packages` packs a solution and publishes it to nuget.org. It is an action, not a workflow, so
nuget.org sees the project's own workflow file:

```yaml
permissions:
  contents: read
  id-token: write

jobs:
  publish:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
      - uses: Ryokutek/workflows/publish-packages@v1
        with:
          user: my-nuget-account
```

No key is stored. The package owner allows it once on nuget.org: account menu, *Trusted Publishing*, a new
policy with the GitHub owner, the repository, and the workflow's file name. Raise `<Version>` to publish; a
version that already exists is skipped.

## Change

`v1` is what projects use: move the tag after a compatible change, and start `v2` for a breaking one.
Actions from other authors are used by major version.
