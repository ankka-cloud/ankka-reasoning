---
title: Releasing
description: What pushing a version tag publishes, what each part needs outside the repository, how to prove the release path locally first, and what to check afterwards.
kind: contributing
related: [contributing/documentation.md, deploy/deploy-on-ankka.md, concepts/layers.md]
---

# Releasing

A release is a tag. Pushing `v0.1.0` to the repository publishes everything a version of
ankka-reasoning consists of, and nothing else ever publishes: not a merge, not a commit to `main`,
not a command run by hand. The workflow is
[`.github/workflows/release.yml`](https://github.com/ankka-cloud/ankka-reasoning/blob/main/.github/workflows/release.yml).

## What a tag publishes

| Job | Publishes | To |
|---|---|---|
| `release-page` | the release page, with generated notes | GitHub releases |
| `libraries` | `ankka-reasoning-graph`, `ankka-reasoning-belief`, `ankka-reasoning-market`, `ankka-reasoning-process`, signed, with sources and documentation | `https://maven.ankka.cloud`, group `cloud.ankka` |
| `image` | the service's image, tagged with the version and `latest`; then the service descriptor naming that image and the graph sink's descriptor naming the sink image the build pins, attached to the release page | `ghcr.io/ankka-cloud/ankka-reasoning` |
| `marketplace` | the documentation as a Claude Code plugin, at this version | the repository `ankka-cloud/ankka-marketplace` |

The same tag publishes the documentation site, from `docs.yml`, so the site and the plugin both
describe the newest release.

A tag with a hyphen, such as `v0.2.0-rc.1`, is a pre-release. It gets the release page, marked as a
pre-release, and nothing reaches a registry.

## The version is the tag

The version comes from git and from nowhere else. sbt-dynver reads the nearest tag: on the commit
tagged `v0.1.0` the build's version is `0.1.0`, and a commit past it or a tree with a changed file
is a `-SNAPSHOT`. Two rules follow.

- `version` is never set in the build. Setting it overrides the tag without saying so.
- No tracked file holds the version. The plugin's manifest says `0.0.0` in the tree, and the release
  job writes the version into its own checkout before copying the plugin out.

Every job that builds refuses a version that is not the tag's, so a dirty checkout fails by name and
does not publish a snapshot.

## What nothing can undo

A published version is never replaced or removed, and the four module names are permanent
once published. So:

- never move or re-push a tag that has published;
- never publish by hand;
- a mistake in a release is fixed by the next version.

A re-run of the workflow for a tag is safe: the `libraries` job asks `maven.ankka.cloud` whether the
version is there and publishes nothing a second time, the image is pushed again under the same tag,
and the `marketplace` job finds nothing to commit.

## When a release fails part-way

After `access` the jobs are independent, so a release can publish some things and not others. A re-run of a failed
job runs the workflow as it was at the tag, which is enough when the cause was outside the
repository, such as a secret that was missing or lacked a permission: fix that and re-run the job.

When the cause is in the workflow or the build, the tag cannot be mended, because a tag is not moved.
Fix it on `main` and release the next version. The version that failed keeps whatever it did
publish, and the notes on its release page should say what it lacks.

## What has to exist outside the repository

Three secrets and a variable, which are the organisation's and are given to this repository, and one
setting made after the first release.

| Needed | For | What it is |
|---|---|---|
| `PGP_SECRET` | `libraries` | the signing key: `gpg --armor --export-secret-keys <id> \| base64` |
| `PGP_PASSPHRASE` | `libraries` | that key's passphrase |
| `RELEASE_APP_PRIVATE_KEY`, and the variable `RELEASE_APP_CLIENT_ID` | `libraries`, `marketplace` | the `ankka-release` GitHub App, which may write to `ankka-cloud/maven` and `ankka-cloud/ankka-marketplace` |
| the package made public | `image` | a package on `ghcr.io` is private when first pushed; set `ankka-reasoning` to public in the package's settings, once |

The image is pushed with the workflow's own token and needs no secret. The `access` job
runs first and checks the rest, so a release that lacks a secret or a permission fails before anything is
published; `gh workflow run release-access` asks the same at any time. The libraries also go to Maven
Central when the repository variable `PUBLISH_TO_CENTRAL` is `true`, with a user token from the Central
Portal in `SONATYPE_USERNAME` and `SONATYPE_PASSWORD`.

## Prove the path before the tag

Everything a release does except the upload can be run on a laptop.

What the `libraries` job would publish, into a directory in place of `maven.ankka.cloud`:

```bash
sbt -Dreasoning.release.local=/tmp/reasoning-release publish
find /tmp/reasoning-release -name '*.pom'
```

```text
/tmp/reasoning-release/cloud/ankka/ankka-reasoning-belief_3/<version>/ankka-reasoning-belief_3-<version>.pom
/tmp/reasoning-release/cloud/ankka/ankka-reasoning-graph_3/<version>/ankka-reasoning-graph_3-<version>.pom
/tmp/reasoning-release/cloud/ankka/ankka-reasoning-market_3/<version>/ankka-reasoning-market_3-<version>.pom
/tmp/reasoning-release/cloud/ankka/ankka-reasoning-process_3/<version>/ankka-reasoning-process_3-<version>.pom
```

Four modules and no fifth: the job checks the same of the bundle it uploads. The image and the
descriptor as the `image` job builds them, without pushing:

```bash
DOCKER_REPOSITORY=ghcr.io/ankka-cloud sbt service/Docker/publishLocal deployDescriptors
grep '"image"' target/deploy/service.json
```

```text
    "image": "ghcr.io/ankka-cloud/ankka-reasoning:<version>",
```

And the plugin the `marketplace` job would copy is current when the documentation check passes:

```bash
just docs
```

## Cut a release

From `main`, with the pull request that leads to it merged and green:

```bash
git switch main && git pull
git tag v0.1.0
git push origin v0.1.0
```

Then check each thing it published:

- the workflow run for the tag, every job green;
- the release page, with `ankka-reasoning-0.1.0-service.json` and `ankka-reasoning-0.1.0-graph-sink.json` attached;
- `docker pull ghcr.io/ankka-cloud/ankka-reasoning:0.1.0`, from a machine that is not logged in to `ghcr.io`;
- `https://maven.ankka.cloud/cloud/ankka/ankka-reasoning-belief_3/0.1.0/ankka-reasoning-belief_3-0.1.0.pom`,
  which the job waits for;
- the `ankka-reasoning` entry in ankka-marketplace's manifest, at the version.

The first release also needs the image's package made public, as
[What has to exist outside the repository](#what-has-to-exist-outside-the-repository) says.
