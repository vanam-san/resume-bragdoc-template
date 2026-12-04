# Architecture

```mermaid
flowchart TD
    Resume["Resume content · src/resume.typ"] --> Typst["Typst 0.15.1 in Docker Compose"]
    Bragdoc["Brag document content · src/bragdoc.typ"] --> Typst
    Helpers["Layout and entry helpers · src/functions.typ"] -->|imported by| Resume
    Helpers -->|imported by| Bragdoc
    Assets["IBM Plex Sans fonts and optional photo"] --> Typst
    Task["Task · compile, watch, previews"] --> Typst
    Check["GitHub Actions · PDF build check"] --> Typst
    Typst --> PDFs["Resume and brag document PDFs"]
    Typst -->|preview task| PNGs["First-page PNG previews"]
    PNGs --> Readme["README"]
    Check -->|successful master push| Release["GitHub Actions · release job"]
    Release -->|compiles versioned PDFs| Typst
    Release --> GitHub["GitHub release · tag, notes, PDF assets"]
    Owners["GitHub Actions · CODEOWNERS sync"] -->|reads contributors and writers| API["GitHub API"]
    Owners -->|updates| File[".github/CODEOWNERS"]
```

The Typst entry points hold sample content and call the shared renderers. Compose mounts the repository and sets the bundled font directory. Task runs the same compiler for local builds and watches source changes in development mode.

The release workflow checks both PDFs before publishing. Copies of the template publish the resume by default and can opt in to the brag document through `PUBLISH_BRAGDOC`. The CODEOWNERS workflow runs independently and uses GitHub contributor and collaborator data to update ownership.

Sources include [the Typst entry points](../src), [Taskfile](../TASKFILE.yml), [Compose configuration](../compose.yaml), [release workflow](../.github/workflows/release.yml), and [CODEOWNERS workflow](../.github/workflows/codeowners.yml).
