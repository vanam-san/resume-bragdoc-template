# Contributing

Thanks for your interest in contributing to this template! Here are some guidelines to help you get started.

## How to Contribute

1. **Fork the repository**
2. **Create a branch** for your feature or fix
3. **Make your changes**
4. **Test locally** with `task compile` or `task dev`
5. **Submit a pull request**

## Getting Started

### Prerequisites

- Docker running with Compose v2 or later
- [Task](https://taskfile.dev/installation/) (optional, for convenience)

### Local Development

```bash
# Clone your fork
git clone https://github.com/<your-username>/resume-bragdoc-template.git
cd resume-bragdoc-template

# Watch for changes (live preview)
task dev

# Compile without Task
docker compose run --rm typst compile src/resume.typ src/resume.pdf
docker compose run --rm typst compile src/bragdoc.typ src/bragdoc.pdf
```

## Guidelines

### Code Style

- Keep formatting functions in `src/functions.typ`
- Data files (`resume.typ`, `bragdoc.typ`) should only contain content, not styling
- Follow existing patterns for new functions
- Use builder helpers (`company-entry`, `role-entry`, etc.) for brag doc data

### Commit Messages

- Use [Conventional Commits](https://www.conventionalcommits.org/): `type: subject`
- Common types: `feat`, `fix`, `docs`, `refactor`, `chore`, `ci`
- Start the subject with a verb in imperative mood (e.g., "Add", "Fix", "Update")
- Keep the subject line under 72 characters

Examples:
- `feat: add render-metrics function for bragdoc`
- `fix: date range formatting for empty end dates`
- `docs: update README with function reference`

### Pull Requests

- Keep PRs focused on a single change
- Describe what you changed and why
- Test your changes locally before submitting
- Update documentation if adding new features
- Regenerate previews with `task previews` when changing visible sample content or layout
- Use fictional examples and image assets you have permission to share

### Issues

- Use issues to report bugs or suggest features
- Include steps to reproduce for bug reports
- Check existing issues before creating a new one

## Releases

Pushes to `master` create a `v1.N` release after both PDFs compile. Put `[skip release]` in the head commit message to skip that push's release. The upstream template publishes both demos. For other repositories, see the [brag document opt-in instructions](../README.md#opt-in-to-brag-document-releases).

## What Can I Contribute?

- **Bug fixes** - Fix rendering issues or broken layouts
- **New features** - Add new section types or formatting options
- **Documentation** - Improve README or add examples
- **Templates** - Create variants for different industries or roles
- **Accessibility** - Improve PDF accessibility or screen reader support

## Style Guide for New Sections

If adding a new section to the resume or brag document:

1. Create a `render-{section-name}` function in `functions.typ`
2. Add an empty-input guard via `as-array(...)`: accept arrays, single values, and `""`/`none` (hidden fields)
3. Follow the existing heading style (level 2 with horizontal rule)
4. Document the function's fields in a comment above it in `functions.typ`, and update the README if users need to edit something new
5. Use `ext-link` for URLs (handles pasted `https://…` without doubling) and `parse-bold` for user-facing text fields

## Questions?

If you have questions about contributing, feel free to open an issue asking for clarification.
