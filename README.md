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
place in the registry and the variables these workflows read. No secrets are stored in any project: a job
logs in to AWS with a short-lived token from GitHub.

**Images are tagged `<version>-<branch>`**, such as `1.0.57-develop`. The project chooses the first two numbers
(`version`), and the build counts the third.

**The same code is built once.** When a tested branch is merged unchanged, the release ships the very same
image under the same number: `1.0.57-develop` becomes `1.0.57-main`. To recognize unchanged code, every image
also carries a technical `tree-…` tag named after the exact files it was built from. So nothing about an environment may be baked into an image: test and
production differ only in their app files.

## Change

`v1` is what projects use: move the tag after a compatible change, and start `v2` for a breaking one.
Actions from other authors are used by major version.
