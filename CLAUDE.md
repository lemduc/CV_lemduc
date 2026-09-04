# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a LaTeX-based CV repository using the Awesome-CV template (https://github.com/posquit0/Awesome-CV). The repository maintains four document variants with different levels of detail and content sections.

## Building Documents

Use the Makefile to build documents:

```bash
make              # Build full CV (default)
make cv           # Build full CV (cv.pdf)
make cv_short     # Build short CV (cv_short.pdf)
make cv_staff     # Build staff-level CV (cv_staff.pdf)
make coverletter  # Build cover letter (coverletter.pdf)
make build-all    # Build all documents
make clean        # Remove build artifacts (keep PDFs)
make clean-all    # Remove all generated files including PDFs
make update-version # Update version and date to current
```

## Version Management

The repository uses centralized version/date management through `version.tex`:

- **version.tex** - Contains `\cvversion` and `\cvdate` commands used across all documents
- **update-version.sh** - Script to update version and date to current month/year
- To update: Run `make update-version` or `./update-version.sh`

This ensures consistent dates across all CV documents and the README.

Alternatively, compile directly using XeLaTeX:

```bash
xelatex cv.tex           # Full CV with research, patents, publications
xelatex cv_short.tex     # Short CV focused on education and skills
xelatex cv_staff.tex     # Staff-level CV for senior roles
xelatex coverletter.tex  # Cover letter template
```

LaTeX build artifacts (`.aux`, `.log`, `.synctex.gz`, `.fls`, `.fdb_latexmk`, `.out`) are gitignored and should not be committed.

## Architecture

### Document Structure

The repository uses a modular architecture where each main document
(cv.tex, cv_short.tex, cv_staff.tex, coverletter.tex) imports content sections via
`\input{}`. Sections live in one of two kinds of directories:

- **Variant directories** (`cv/`, `cv_short/`, `cv_staff/`, `coverletter/`) — hold
  sections written specifically for that document variant.
- **`shared/` directory** — holds sections reused verbatim across variants:
  `research.tex`, `patents.tex`, `honors.tex`, `education.tex`. Edit a file here
  once and every variant that inputs it picks up the change. **cv.tex** and
  **cv_staff.tex** pull these from `shared/`; **cv_short.tex** deliberately keeps
  its own shorter copies in `cv_short/` instead.

Per-variant breakdown:

- **cv.tex** → `cv/` + `shared/`
  - Full curriculum vitae with comprehensive details
  - Active inputs: `cv/summary`, `cv/experience`, `cv/projects`, `shared/research`,
    `shared/patents`, `cv/pubs`, `shared/honors`, `shared/education`, `cv/skills`,
    `cv/presentation`, `cv/services`
  - Optional (commented out): `cv/courses`, `cv/extracurricular`, `cv/writing`,
    `cv/committees`

- **cv_short.tex** → `cv_short/` (+ a few optional `cv/` sections)
  - Condensed version emphasizing education and skills
  - Active inputs: `cv_short/summary`, `cv_short/education`, `cv_short/experience`,
    `cv_short/projects`, `cv_short/skills`, `cv_short/courses`, `cv_short/honors`
  - Optional (commented out): `cv_short/research`, `cv_short/pubs`,
    `cv/presentation`, `cv/extracurricular`, `cv/writing`, `cv/committees`
  - Note: uses its **own** education/honors/research in `cv_short/`, not `shared/`

- **cv_staff.tex** → `cv_staff/` + `shared/`
  - Staff-level CV for senior/principal engineer roles
  - Active inputs: `cv_staff/summary`, `cv_staff/experience`, `cv_staff/projects`,
    `cv_staff/skills`, `shared/patents`, `shared/research`, `shared/honors`,
    `shared/education`
  - Focus: Leadership impact and technical expertise
  - Optional (commented out): `cv_staff/pubs`

- **coverletter.tex** → `coverletter/` directory
  - Modular cover letter; personal information matches the CV
  - Active inputs: `coverletter/about_me`, `coverletter/why_position`,
    `coverletter/what_i_bring` — edit these per job application

### Configuration

Each main `.tex` file contains:
- Document class configuration (paper size: letterpaper for all documents)
- Page geometry settings (margins, footskip)
- Font directory specification (`fonts/` contains custom fonts)
- Color scheme (default: awesome-red, customizable to other Awesome-CV colors)
- Personal information in preamble (name, position, contact details)
- Section imports using `\input{}` commands (cv.tex and cv_short.tex)

### Customization Points

When editing the CV:
- **Personal details**: Edit the preamble of the main .tex file (lines 54-69 in cv.tex)
- **Content sections**: Edit the corresponding .tex file in cv/, cv_short/, or cv_staff/ directories
- **Shared sections** (research, patents, honors, education): Edit the file in
  `shared/` — changes propagate to cv.tex and cv_staff.tex at once. (cv_short.tex
  is intentionally not wired to `shared/`; edit `cv_short/` for it.)
- **Cover letter**: Edit the section files in `coverletter/` per application
- **Layout/spacing**: Adjust `\vspace{}` commands between sections in the main file
- **Sections included**: Comment/uncomment `\input{}` lines in the main file
- **Color scheme**: Change `\colorlet{awesome}{awesome-red}` to other Awesome-CV colors
- **Paper size**: Modify `\documentclass` line (letterpaper vs a4paper)

### Section Files

Each section file (e.g., `cv/experience.tex`, `cv/pubs.tex`, `shared/education.tex`,
`coverletter/about_me.tex`) contains LaTeX content for that specific section. These
files use Awesome-CV custom environments and commands defined in `awesome-cv.cls`.
Files under `shared/` are designed to be variant-agnostic so they can be `\input`
by more than one main document.

## Quality Assurance

### LaTeX Linting

The repository includes automated LaTeX linting with `chktex`:
- **GitHub Actions**: Lints the three main files (`cv.tex`, `cv_short.tex`, `cv_staff.tex`)
  on every push. Lint is **non-blocking** (`|| true` + `continue-on-error`) — it reports
  warnings but never fails the build.
- **Local usage**: Run `chktex -q -n 1 -n 2 -n 3 -n 8 -n 13 -n 25 -n 36 cv.tex`
- Disabled warnings: 1, 2, 3, 8, 13, 25, 36 (common false positives in CV templates)

### Pre-commit Hooks

Pre-commit hooks prevent common mistakes:
- **Setup**: Run `./setup-hooks.sh` or `pre-commit install`
- **Hooks included**:
  - Automatically runs `make clean` before commits
  - Checks for trailing whitespace and line endings
  - Prevents committing large files (>5MB)
  - Lints LaTeX files with chktex (warnings only)
  - Blocks LaTeX build artifacts from being committed
- **Bypass**: Use `git commit --no-verify` if needed
- **Manual run**: `pre-commit run --all-files`

### GitHub Actions

The CI/CD workflow (`.github/workflows/build-cv.yml`):
- Triggers on push to master and pull requests
- Lints `cv.tex`, `cv_short.tex`, `cv_staff.tex` with chktex (non-blocking, see above)
- Builds all four variants: `cv`, `cv_short`, `cv_staff`, `coverletter` (the coverletter
  step is `continue-on-error`, so its failure does not fail the build)
- Uploads the four PDFs as artifacts (90-day retention)
- Can be manually triggered via workflow_dispatch

### Release Automation

The release workflow (`.github/workflows/release.yml`):
- Triggers when a version tag is pushed (e.g., `v2025.11`)
- Builds all CV documents
- Creates SHA256 checksums for verification
- Automatically creates a GitHub release
- Attaches PDFs and checksums to the release

To create a release:
```bash
git tag v2025.11
git push origin master --tags
```

**Note**: PDFs are now gitignored. To access built PDFs:
- Download from GitHub Releases (for tagged versions)
- Download from GitHub Actions artifacts (for any commit)

## Key Files

- `awesome-cv.cls` - Awesome-CV class file defining document structure and styling
- `fontawesome.sty` - FontAwesome icon package for social media icons
- `fonts/` - Custom font files used by the template
- `shared/` - Section files reused across variants (research, patents, honors, education)
- `cv/`, `cv_short/`, `cv_staff/` - Variant-specific section files
- `coverletter/` - Modular cover letter section files
- `version.tex` - Centralized version and date information
- `Makefile` - Build automation and common tasks
- `update-version.sh` - Script to update version/date
- `setup-hooks.sh` - Script to setup pre-commit hooks
- `.pre-commit-config.yaml` - Pre-commit hooks configuration
- `.gitignore` - Excludes LaTeX build artifacts, IDE files, and PDFs
- `.editorconfig` - Editor configuration for consistent formatting
- `.github/workflows/build-cv.yml` - GitHub Actions CI/CD workflow
- `.github/workflows/release.yml` - GitHub Actions release automation workflow
