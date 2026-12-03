# Contributing & Workflow Guidelines

## Branching Strategy
- **Base Branch:** `main` (production-ready and stable).
- **Working Branch:** `dev` (all active development, features, refactors, and styling work happen here).
- **Pull Requests:** Work is submitted from `dev` to `main` via Pull Requests to maintain a clean review history and CI validation trail.
- Direct pushes to `main` are strictly prohibited.

---

## Commit Message Standards

Commit early and commit often. Every discrete bug fix, refactor, styling update, or documentation addition must be committed individually with clear, conventional prefixes:

| Prefix | Usage | Example |
|---|---|---|
| `feat:` | New feature or functional capability | `feat(shelf): add local score cache for fast narrowing` |
| `fix:` | Bug fix or issue resolution | `fix(demo): resolve favicon 404 error with inline SVG handler` |
| `refactor:` | Code restructuring without functional change | `refactor(ui): convert fixed 1600x900 stage to CSS Grid layout` |
| `update:` | Updates to existing components or assets | `update(styles): apply antislop design tokens and surface elevation` |
| `feed:` | Feeding data, vocabularies, or new test cases | `feed(lexicon): add regional Indian brand synonyms and slang` |
| `readme:` | Documentation updates in README or markdown files | `readme: update architecture flow diagram and evaluation table` |
| `docs:` | Documentation changes in `/docs` | `docs: add antislop design standards and contributing guide` |
| `ci:` | Continuous integration and GitHub Actions | `ci: configure automated test matrix and benchmark workflow` |
| `test:` | Adding or updating unit tests | `test(agent): add test coverage for compound Hindi-English prices` |

---

## Pre-Commit Verification Workflow

Before pushing commits to `dev`, execute the project verification suite locally:

1. **Unit Tests:**
   ```bash
   python -m unittest discover -s tests -v
   ```
   Must pass 100% with 0 failures or errors.

2. **Parser Accuracy:**
   ```bash
   python tools/check_parse.py
   ```
   Must achieve 1.000 accuracy across all 5 filter categories (category, colour, size, brand, max_price).

3. **Benchmark Evaluation:**
   ```bash
   python kit/evaluate.py --agent agent.py
   ```
   Must maintain 0 wrong commits, 1.00 search/request, and score >= 45.2.

4. **Syntax Compilation Check:**
   ```bash
   python -m py_compile agent.py kit/*.py anticipate/*.py tools/*.py demo/*.py tests/*.py
   ```

---

## GitHub Collaboration & Issue Tracking

1. **Issue Tracking:** Major deliverables and bug reports must be tracked with GitHub Issues.
2. **Pull Requests:** Open draft PRs or feature PRs with clear bulleted summaries linking to the corresponding issues (`Fixes #...`).
3. **CI Pipeline:** Ensure GitHub Actions checks pass before merging any PR into `main`.
