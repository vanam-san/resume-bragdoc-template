# Technology stack and dependencies

| Component | Version or constraint | Use |
| --- | --- | --- |
| Typst | `0.15.1` image tag, no digest declared | Compiles both documents and PNG previews. [Compose configuration](../compose.yaml) |
| Docker Engine and Compose | Engine must be running. Compose v2 or later. Exact versions unpinned. | Runs the Typst image and mounts the source tree. [README](../README.md) |
| Task | Taskfile schema `3`. Task executable version unpinned. | Optional shortcuts for compile, watch, and previews. [Taskfile](../TASKFILE.yml) |
| IBM Plex Sans | Four vendored TTF files. No font package version declared. | Regular, italic, bold, and bold italic. [Font files and license](../src/fonts) |
| GitHub Actions runner | `ubuntu-latest` rolling label | Runs the release and CODEOWNERS workflows. [Workflows](../.github/workflows) |
| GitHub checkout action | `actions/checkout@v7` major tag, no commit SHA declared | Checks out source and release history in CI. [Workflows](../.github/workflows) |
| Git, Bash, GitHub CLI, and shell utilities | Runner-provided versions unpinned | Build checks, release tag and note generation, and CODEOWNERS synchronization. [Workflows](../.github/workflows) |
| Dependabot | Configuration schema `2` | Checks Docker Compose and GitHub Actions dependencies weekly. [Configuration](../.github/dependabot.yml) |

The entry points import the local `functions.typ` module. The repository declares no external Typst packages or dependency lockfile.
