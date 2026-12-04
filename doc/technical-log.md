# Technical log

Generated from commits reachable from local Git refs with upstream `master` at `b9b5619`. The checkout is non-shallow and includes the root commit `cd19c42`. Merge paths are measured against the first parent. Status codes use Git's `A` (added) and `M` (modified).

## Documentation snapshot

Adds the project instructions, architecture diagram, technical log, dependency inventory, and release log. The snapshot receives its commit ID when committed.

- `A` `AGENTS.md`
- `A` `doc/architecture.md`
- `A` `doc/releases.md`
- `A` `doc/technical-log.md`
- `A` `doc/technology-stack.md`

## `b9b56192f212cf6730b67238e3f845ee25844da8`

Refreshes the generated CODEOWNERS file from repository contributor and collaborator data.

- `M` `.github/CODEOWNERS`

## `067f1921e1ed2d2597f2917127679feb89eac025`

Adds a default-branch workflow that intersects contributors with collaborators who have write access and generates CODEOWNERS.

- `A` `.github/CODEOWNERS`
- `A` `.github/workflows/codeowners.yml`

## `6e4a58ac7f5c2192216f3c3ccf662d66c01a4108`

Moves builds to Compose-pinned Typst, refreshes sample content and previews, adds optional photo support, and revises release and contributor settings.

- `M` `.github/CODE_OF_CONDUCT.md`
- `M` `.github/CONTRIBUTING.md`
- `M` `.github/dependabot.yml`
- `M` `.github/release.yml`
- `M` `.github/workflows/release.yml`
- `M` `README.md`
- `M` `TASKFILE.yml`
- `A` `compose.yaml`
- `M` `preview-bragdoc.png`
- `M` `preview-resume.png`
- `A` `src/Elmo.jpg`
- `M` `src/bragdoc.typ`
- `A` `src/fonts/OFL.txt`
- `M` `src/functions.typ`
- `M` `src/resume.typ`

## `4a4d803dbec25b495654216454630dd0420e22ec`

Applies the template refresh on another local ref, including Compose builds, optional photo support, and updated documentation and previews.

- `M` `.github/CODE_OF_CONDUCT.md`
- `M` `.github/CONTRIBUTING.md`
- `M` `.github/dependabot.yml`
- `M` `.github/release.yml`
- `M` `.github/workflows/release.yml`
- `M` `README.md`
- `M` `TASKFILE.yml`
- `A` `compose.yaml`
- `M` `preview-bragdoc.png`
- `M` `preview-resume.png`
- `A` `src/Elmo.jpg`
- `M` `src/bragdoc.typ`
- `A` `src/fonts/OFL.txt`
- `M` `src/functions.typ`
- `M` `src/resume.typ`

## `aeb5e58eab603101de37666bef6fde23765b178e`

Merges renderer and sample fixes together with the shorter customization guide.

- `M` `README.md`
- `M` `preview-bragdoc.png`
- `M` `preview-resume.png`
- `M` `src/bragdoc.typ`
- `M` `src/functions.typ`
- `M` `src/resume.typ`

## `acc627da44457f45ef3db0f5667931162d94f016`

Replaces the long README reference with a five-step customization guide.

- `M` `README.md`

## `882d8b347383c04d630e8b036d10e99db7114e1a`

Adds literal asterisk handling, labeled profiles, compact spacing and short dates, and refreshes page breaks and previews.

- `M` `preview-bragdoc.png`
- `M` `preview-resume.png`
- `M` `src/bragdoc.typ`
- `M` `src/functions.typ`
- `M` `src/resume.typ`

## `cfd547741793a33ea609fc36bf246731111422e6`

Merges bundled fonts, hardened helpers, watch changes, and pull request compile checks into the release branch.

- `M` `.gitattributes`
- `M` `.github/CONTRIBUTING.md`
- `M` `.github/workflows/release.yml`
- `M` `README.md`
- `M` `TASKFILE.yml`
- `A` `src/fonts/IBMPlexSans-Bold.ttf`
- `A` `src/fonts/IBMPlexSans-BoldItalic.ttf`
- `A` `src/fonts/IBMPlexSans-Italic.ttf`
- `A` `src/fonts/IBMPlexSans-Regular.ttf`
- `M` `src/functions.typ`

## `688ba09a01e404a916de5d8c8e4d8ebf7af4a943`

Documents the bundled fonts, rendering helpers, and contributor conventions.

- `M` `.github/CONTRIBUTING.md`
- `M` `README.md`

## `985fe540655668ab42710772241e3dd3a369a42d`

Adds a pull request compilation check and strengthens release tag selection.

- `M` `.github/workflows/release.yml`

## `4894a449f612cb98417797e3aa6261e42d1c05c4`

Runs document watchers concurrently and points compilation at the bundled fonts.

- `M` `TASKFILE.yml`

## `77cf69cef02b64b263b3044528a3aecb2b52db05`

Hardens rendering helpers against optional input and switches the layout to IBM Plex Sans.

- `M` `src/functions.typ`

## `2b14d3a8180f6cb99a4b71615a279dd5b6c6db3a`

Adds four IBM Plex Sans font files and marks them as binary assets.

- `M` `.gitattributes`
- `A` `src/fonts/IBMPlexSans-Bold.ttf`
- `A` `src/fonts/IBMPlexSans-BoldItalic.ttf`
- `A` `src/fonts/IBMPlexSans-Italic.ttf`
- `A` `src/fonts/IBMPlexSans-Regular.ttf`

## `e1bc936be842301aff0a6406f32fc2177b6ac52d`

Merges master into dev with a tree identical to the first parent.

No file changes relative to the first parent.

## `a02acc53b02dcec5c8535351e2f4d07d87b664b1`

Deduplicates changelog sections in the dev release workflow.

- `M` `.github/workflows/release.yml`

## `a4958d5a2600cb68405eb0b2ef439c59e20c4623`

Adds the template project entries to both documents on the dev line.

- `M` `src/bragdoc.typ`
- `M` `src/resume.typ`

## `70fa5fa41b81336f6a3502e0ce64a2cb7304b78e`

Repairs the dev release workflow after a broken merge.

- `M` `.github/workflows/release.yml`

## `e8c8e549b123d24bb7c1ba63cf3fcb2ab03e54d2`

Deduplicates changelog sections in the release workflow.

- `M` `.github/workflows/release.yml`

## `2b13e40f269740235f63395683c0a55a1be5dbe5`

Adds a project entry for the template to both sample documents.

- `M` `src/bragdoc.typ`
- `M` `src/resume.typ`

## `ec183d298cfa0ee946fd343ff4c168aa78290240`

Rebuilds the release workflow after a merge left its startup configuration broken.

- `M` `.github/workflows/release.yml`

## `1b63fa8c9128fd7a56a294862d9f39fdffd198d5`

Merges refreshed sample content and previews, contributor guidance, contact formatting, and release automation.

- `M` `.github/CODE_OF_CONDUCT.md`
- `M` `.github/CONTRIBUTING.md`
- `M` `.github/release.yml`
- `M` `.github/workflows/release.yml`
- `M` `README.md`
- `A` `preview-bragdoc.png`
- `A` `preview-resume.png`
- `M` `src/bragdoc.typ`
- `M` `src/functions.typ`
- `M` `src/resume.typ`

## `0eec915740264443f96fbbb42b59e2532ab662b0`

Merges master into dev and changes the release workflow during integration.

- `M` `.github/workflows/release.yml`

## `aa870d22908942a9e96ca51aa4e46ab03d5c61c8`

Merges the release tag and changelog workflow refactor.

- `M` `.github/workflows/release.yml`

## `682aa1201a8ad4a67419bdcc3095d833f6141a3a`

Refactors release version selection and changelog generation.

- `M` `.github/workflows/release.yml`

## `be88565ef3fa8956493ffe27cb383b2c5c8dd383`

Merges bold markup support, empty-field handling, and README updates.

- `M` `README.md`
- `M` `src/bragdoc.typ`
- `M` `src/functions.typ`
- `M` `src/resume.typ`

## `fda086a6a453432eb09d50dc4100b21e39f94c2c`

Merges the Typst comment cleanup across both entry points and the shared helper file.

- `M` `README.md`
- `M` `src/bragdoc.typ`
- `M` `src/functions.typ`
- `M` `src/resume.typ`

## `175b8c0291433579a918cdee447b5768b8bb72c4`

Merges the contributor guide, code of conduct, and README function reference.

- `A` `.github/CODE_OF_CONDUCT.md`
- `A` `.github/CONTRIBUTING.md`
- `M` `README.md`

## `849ee76519bede5a614c1e7863456b2ae1fd04b9`

Adds README previews and updates release guidance and reporting instructions.

- `M` `.github/CODE_OF_CONDUCT.md`
- `M` `.github/CONTRIBUTING.md`
- `M` `README.md`
- `A` `preview-bragdoc.png`
- `A` `preview-resume.png`

## `04a6e1681f8f6fdf09314737bc67332c35421e36`

Revises fictional sample content in both Typst entry points.

- `M` `src/bragdoc.typ`
- `M` `src/resume.typ`

## `a45ba2c053cd3d2dae60c1ee36d2e575199fb1d0`

Formats the contact row with pipe separators and omits empty fields.

- `M` `src/functions.typ`

## `3aa3b119c7d24399bbc403688f46b42b59a3bb2a`

Automates releases on master pushes and configures categorized change notes.

- `M` `.github/release.yml`
- `M` `.github/workflows/release.yml`

## `263677f9b19ad1c03c5bb2198485573398cb4ef5`

Adds bold markup and empty-field handling to the renderers and updates the samples and README.

- `M` `README.md`
- `M` `src/bragdoc.typ`
- `M` `src/functions.typ`
- `M` `src/resume.typ`

## `810b0028f93faed79dfea41ec0667640a550df06`

Shortens comments throughout the Typst sources.

- `M` `src/bragdoc.typ`
- `M` `src/functions.typ`
- `M` `src/resume.typ`

## `54781a724d559d10c0c80d489bac8ad451cb2e19`

Reworks the README for public template users and removes the internal review section.

- `M` `README.md`

## `abc1e5cb5615584bf399777d80c2af9feb59fc2f`

Adds a function reference and code review notes to the README.

- `M` `README.md`

## `c35963914d8cea267bca633f8252af95d83c9f84`

Adds a contribution guide covering local development, style, and pull requests.

- `A` `.github/CONTRIBUTING.md`

## `efba1f083ab91f9061c092a22dd2a9a981e11749`

Adds the repository code of conduct.

- `A` `.github/CODE_OF_CONDUCT.md`

## `cd19c4236c9a79028579b131b76b97e0acbdb51e`

Adds the initial Typst templates and shared helpers, build tasks, release configuration, and project documentation.

- `A` `.gitattributes`
- `A` `.github/dependabot.yml`
- `A` `.github/release.yml`
- `A` `.github/workflows/release.yml`
- `A` `.gitignore`
- `A` `LICENSE`
- `A` `README.md`
- `A` `TASKFILE.yml`
- `A` `src/bragdoc.typ`
- `A` `src/functions.typ`
- `A` `src/resume.typ`
