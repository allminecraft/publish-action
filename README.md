# Publish to allminecraft

A GitHub Action that publishes a release of your [allminecraft](https://allminecraft.net) post from your release workflow. It signs your build with a Sigstore attestation, uploads 1 to 3 files and creates the release. No secret to create or store: it authenticates with GitHub's own OIDC token.

Full guide: <https://allminecraft.net/docs/publish-from-github/>

The Action runs on Node 24 (`runs.using: node24`).

## Usage

First set up a GitHub publisher for your post on allminecraft (the Releases tab of the post's editor, under GitHub publishing). Then:

```yaml
name: Release
on:
  release:
    types: [published]

permissions:
  contents: read
  id-token: write      # lets the Action prove which run it is
  attestations: write  # lets the Action attest your build

jobs:
  publish:
    runs-on: ubuntu-latest # publishing needs a GitHub-hosted runner and a public repository
    steps:
      - uses: actions/checkout@v4
      - run: ./gradlew build
      - uses: allminecraft/publish-action@v1
        with:
          post-id: 1234
          files: |
            build/libs/*.jar
            !build/libs/*-sources.jar
            !build/libs/*-dev.jar
          loaders: fabric
          game-versions: 1.21.1,1.21.4
```

### Permissions

`id-token: write` is required. Without it the Action fails with a message naming the fix. `attestations: write` lets the build attestation be stored on GitHub, and `contents: read` is needed for checkout. See <https://allminecraft.net/docs/publish-from-github/#permissions>.

## Inputs

| Input | Required | Description |
|---|---|---|
| `post-id` | yes | The numeric id of your post on allminecraft. |
| `files` | yes | Glob of the files to publish (1 to 3 matches). Use several lines to exclude files: a line starting with `!` removes what it matches. |
| `primary` | no | File name of the primary file. Defaults to the match with the shortest file name. |
| `version` | no | Release version. Defaults to the tag name without a leading `v`. |
| `name` | no | Release name. |
| `channel` | no | `release`, `beta` or `alpha`. Defaults from the GitHub release: a prerelease is `beta` (`alpha` if the tag contains "alpha"), otherwise `release`. |
| `changelog` | no | Changelog in Markdown. Defaults to the GitHub release body. |
| `loaders` | no | Comma-separated loaders. |
| `game-versions` | no | Comma-separated Minecraft versions. |
| `api-url` | no | Defaults to `https://allminecraft.net`. Change it only to publish to staging. |
| `github-token` | no | Defaults to `${{ github.token }}`. Lets `@actions/attest` store the attestation on GitHub. It is never sent to allminecraft. |

## Outputs

| Output | Description |
|---|---|
| `release-id` | The id of the created release. |
| `release-url` | The URL of the post's releases page. |
| `status` | `approved` (live now) or `pending` (awaiting review). |

## Errors

A refused publish fails the step with the reason and a link to its entry in the docs, for example `#error-version_exists`. Network failures and server errors are retried up to 3 times with backoff; a refusal (4xx) is never retried.

## Releasing

This directory is developed in the allminecraft monorepo (`web/packages/publish-action`) and exported to the public repo that users reference. To release:

1. `pnpm -C web --filter @allminecraft/publish-action build` and commit the updated `dist/`.
2. Copy `action.yml`, `dist/`, `README.md` and `LICENSE` to the public repo.
3. Tag `v1.x.y` and move the `v1` tag to it.

The repo owner does the pushing.

## License

MIT
