# Publish to allminecraft

A GitHub Action that publishes a release of your [allminecraft](https://allminecraft.net) post from your release workflow. It signs your build with a Sigstore attestation, uploads 1 to 30 files and creates the release. No secret to create or store: it authenticates with GitHub's own OIDC token.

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

### Several files, several Minecraft versions

A release takes 1 to 30 files, and each file can be for different Minecraft versions. Two repo layouts work:

- **One release, a file for each Minecraft version.** One GitHub release with every jar attached; match them all in `files`.
- **A separate release for each Minecraft version.** Tags like `v2.0-1.21` and `v2.0-1.20`. allminecraft strips the Minecraft version from the tag to find the mod version (`2.0`), so a later run for the same mod version adds its files to the same `2.0` release. Choose this layout in the post's Publish from GitHub setup.

Adding to an existing release works only with the separate-release layout, and only while that release is live or awaiting review. With one release for every Minecraft version, running again for a version that exists is refused with `version_exists`. A file added by an author whose releases aren't auto-approved waits for a moderator before it can be downloaded, and a file name that is already in the release is always refused with `version_exists`.

For each file, the first of these that gives at least one known Minecraft version is used:

1. its entry in `allminecraft.json`
2. the file itself (mod manifest, or a pack's `pack.mcmeta`)
3. the file name (`mod-1.21.4.jar`, `pack-1.20.3-1.20.4.zip`)
4. the tag (separate-release layout only)
5. the `game-versions` input, then the defaults from the post's setup

`game-versions` and `loaders` are therefore **fallbacks**: they apply only to files nothing else covered, and no longer override every file. Loaders follow the same order: `allminecraft.json`, the file, the `loaders` input, the defaults.

### allminecraft.json

Optional. If `allminecraft.json` is at the root of the workspace when the step runs (checked out with the repo, or written by your build), the Action sends it with the publish. Without one, allminecraft reads the repo's `allminecraft.json` at the run's commit. (A release asset of that name is read only when importing past releases.) It is never uploaded as a release file, even when `files` matches it.

```json
{
  "files": {
    "K-Pack-*-1.8.9.zip": ["1.8.9"],
    "K-Pack-*-1.9-1.10.2.zip": ["1.9 to 1.10.2"],
    "K-Pack-*-1.21.11.zip": { "gameVersions": ["1.21.11"], "loaders": [] }
  },
  "releases": {
    "v2.0": { "files": { "K-Pack-2.0-1.21.11.zip": ["1.21.10", "1.21.11"] } }
  }
}
```

Keys under `files` are exact file names or patterns (`*` any text, `?` one character); the first match wins, and an entry under `releases["<tag>"].files` beats a top-level one. A value is a list of versions (`"A to B"` is an inclusive range) or `{ "gameVersions": [...], "loaders": [...] }`. Top-level or per-release `gameVersions` / `loaders` apply to the whole release, below a per-file entry. Limits: 64 KB, 200 keys, keys up to 120 characters, up to 50 versions per entry; malformed parts are ignored. See <https://allminecraft.net/docs/publish-from-github/>.

### Permissions

`id-token: write` is required. Without it the Action fails with a message naming the fix. `attestations: write` lets the build attestation be stored on GitHub, and `contents: read` is needed for checkout. See <https://allminecraft.net/docs/publish-from-github/#permissions>.

## Inputs

| Input | Required | Description |
|---|---|---|
| `post-id` | yes | The numeric id of your post on allminecraft. |
| `files` | yes | Glob of the files to publish (1 to 30 matches). Use several lines to exclude files: a line starting with `!` removes what it matches. |
| `primary` | no | File name of the primary file. Defaults to the match with the shortest file name. |
| `version` | no | Release version. Defaults to the tag name without a leading `v`. |
| `name` | no | Release name. |
| `channel` | no | `release`, `beta` or `alpha`. Defaults from the GitHub release: a prerelease is `beta` (`alpha` if the tag contains "alpha"), otherwise `release`. |
| `changelog` | no | Changelog in Markdown. Defaults to the GitHub release body. |
| `loaders` | no | Comma-separated loaders. A fallback, used only for files whose loaders nothing else found. |
| `game-versions` | no | Comma-separated Minecraft versions. A fallback, used only for files whose versions are not found in allminecraft.json, the file itself, its name or its tag. |
| `api-url` | no | Defaults to `https://allminecraft.net`. Change it only to publish to staging. |
| `github-token` | no | Defaults to `${{ github.token }}`. Lets `@actions/attest` store the attestation on GitHub. It is never sent to allminecraft. |

## Outputs

| Output | Description |
|---|---|
| `release-id` | The id of the created release. |
| `release-url` | The URL of the post's releases page. |
| `status` | `approved` (live now) or `pending` (awaiting review). |

## Errors

A refused publish fails the step with the reason and a link to its entry in the docs, for example `#error-version_exists`. A publish whose files don't fit in the post author's storage on allminecraft is refused with `storage_full`. Network failures and server errors are retried up to 3 times with backoff; a refusal (4xx) is never retried.

## Releasing

This directory is developed in the allminecraft monorepo (`web/packages/publish-action`) and exported to the public repo that users reference. To release:

1. `pnpm -C web --filter @allminecraft/publish-action build` and commit the updated `dist/`.
2. Copy `action.yml`, `dist/`, `README.md` and `LICENSE` to the public repo.
3. Tag `v1.x.y` and move the `v1` tag to it.

The repo owner does the pushing.

## License

MIT
