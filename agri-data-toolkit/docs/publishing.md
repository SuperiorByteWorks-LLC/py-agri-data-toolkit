# Publishing to PyPI

> This guide covers publishing the agri-data-toolkit package to PyPI and maintaining the template repository.

## Table of Contents

- [Overview](#overview)
- [PyPI Account Setup](#pypi-account-setup)
- [GitHub Configuration](#github-configuration)
- [Release Workflow](#release-workflow)
- [Test PyPI Testing](#test-pypi-testing)
- [Template Repository](#template-repository)

---

## Overview

The agri-data-toolkit package is published to PyPI using GitHub Actions. The publishing process is integrated into the existing CI workflow and triggers automatically when you push a Git tag starting with `v`.

**Key Points:**

- Publishing is **tag-triggered** only (not automatic on every merge)
- Test PyPI is used for testing before production
- The template repository (`py-agri-data-toolkit`) contains only the minimal toolkit files

---

## PyPI Account Setup

### 1. Create PyPI Account

1. Go to https://pypi.org and click "Register"
2. Complete the registration process
3. Verify your email address

### 2. Generate API Token

1. Log in to PyPI
2. Go to **Account Settings** → **API tokens**
3. Click **Add API token**
4. Set token name: `agri-data-toolkit-github-actions`
5. Set scope: **Project:** `agri-data-toolkit` (or leave empty for new projects)
6. Click **Create token**
7. **Copy the token immediately** (it won't be shown again)

### 3. Create Test PyPI Token

1. Go to https://test.pypi.org
2. Repeat the same process to create a Test PyPI account
3. Generate an API token for Test PyPI

---

## GitHub Configuration

### 1. Add Repository Secrets

Go to your repository settings: **Settings** → **Secrets and variables** → **Actions**

Add these secrets:

| Secret Name      | Value                          |
| ---------------- | ------------------------------ |
| `PYPI_TOKEN`     | Your production PyPI API token |
| `TESTPYPI_TOKEN` | Your Test PyPI API token       |

### 2. Configure GitHub Environments

Create two environments for deployment protection:

**Go to: Settings → Environments**

#### Create `testpypi` Environment

1. Click **New environment**
2. Name: `testpypi`
3. Configure protection rules (optional but recommended):
   - Require review from specific people
   - Wait timer: 0 minutes
4. Add environment secret:
   - Name: `PYPI_TOKEN`
   - Value: Your Test PyPI token

#### Create `pypi` Environment

1. Click **New environment**
2. Name: `pypi`
3. Configure protection rules (recommended for production):
   - Require review from specific people
   - Wait timer: 0 minutes
4. Add environment secret:
   - Name: `PYPI_TOKEN`
   - Value: Your production PyPI token

---

## Release Workflow

### 1. Prepare the Release

Update the version in `pyproject.toml`:

```toml
[tool.poetry]
name = "agri-data-toolkit"
version = "0.1.0"  # Update this version
```

### 2. Commit Version Bump

```bash
git add pyproject.toml
git commit -m "chore(release): bump version to 0.1.0"
git push origin main
```

### 3. Create and Push Tag

```bash
# Create annotated tag
git tag -a v0.1.0 -m "Release version 0.1.0"

# Push tag to trigger publishing
git push origin v0.1.0
```

### 4. Monitor CI

The tag push will trigger the CI workflow:

1. **Phase 1**: Validation and core CI
2. **Phase 2**: Tests and builds
3. **Phase 3**: PyPI publishing (triggered by tag)

Check the Actions tab to monitor progress.

### 5. Verify Publication

Once CI completes successfully:

- Check Test PyPI: https://test.pypi.org/project/agri-data-toolkit/
- Check PyPI: https://pypi.org/project/agri-data-toolkit/

---

## Test PyPI Testing

Before publishing to production PyPI, test with Test PyPI:

### 1. Create Test Tag

```bash
# Create test version tag
git tag -a v0.1.0-test -m "Test release for PyPI publishing"
git push origin v0.1.0-test
```

### 2. Monitor Test Publish

The CI will publish to Test PyPI (configured via the `testpypi` environment).

### 3. Test Installation

```bash
# Create test environment
python -m venv /tmp/test-env
source /tmp/test-env/bin/activate  # On Windows: .\tmp\test-env\Scripts\activate

# Install from Test PyPI
pip install --index-url https://test.pypi.org/simple/ agri-data-toolkit

# Verify installation
python -c "import agri_toolkit; print(agri_toolkit.__version__)"

# Cleanup
deactivate
rm -rf /tmp/test-env
```

### 4. Delete Test Tag (Optional)

```bash
git push --delete origin v0.1.0-test
git tag -d v0.1.0-test
```

### 5. Create Production Tag

Once testing passes:

```bash
git tag -a v0.1.0 -m "Release version 0.1.0"
git push origin v0.1.0
```

---

## Template Repository

The template repository (`SuperiorByteWorks-LLC/py-agri-data-toolkit`) contains a minimal copy of the toolkit without course materials.

### What's Included

- `packages/agri-data-toolkit/` - The complete Python package
- `scripts/` - Essential utility scripts
- `LICENSE` - MIT license
- `README.md` - Toolkit documentation
- `.gitignore` - Git ignore patterns

### What's Excluded

- `docs/` - All project documentation (course-specific)
- `docs/classes/` - Course content
- `docs/agentic/` - Agent instructions
- `docs/project/` - Project tracking
- `slides/` - Course slides
- `apps/` - Startup blueprint application
- `website/` - Static site
- `.crewai/` - AI review agents
- `class-*.pdf`, `class-*.tex` - Course materials

### Creating the Template Repository

1. Go to **Actions** tab in the main repository
2. Select **Create Template Repository** workflow
3. Click **Run workflow**
4. Optionally enable **Dry run** to preview files
5. Click **Run workflow**

The workflow will:

1. Filter and copy only toolkit files
2. Create/update the `py-agri-data-toolkit` repository
3. Set it as a template repository

### Using the Template

Users can create new repositories from this template:

1. Go to: https://github.com/SuperiorByteWorks-LLC/py-agri-data-toolkit
2. Click **Use this template**
3. Follow GitHub's prompts to create a new repository

---

## Troubleshooting

### Publishing Fails

**Check:**

- Version in `pyproject.toml` matches the tag
- GitHub secrets `PYPI_TOKEN` and `TESTPYPI_TOKEN` are set
- GitHub environments `pypi` and `testpypi` are configured
- The version doesn't already exist on PyPI

### Version Already Exists

PyPI doesn't allow overwriting versions. If you need to re-publish:

1. Increment the version in `pyproject.toml`
2. Create a new tag with the new version
3. Push the new tag

### Test PyPI Install Fails

Test PyPI may not have all dependencies. Use:

```bash
pip install --index-url https://test.pypi.org/simple/ \
  --extra-index-url https://pypi.org/simple/ agri-data-toolkit
```

---

## References

- [Poetry Publish Documentation](https://python-poetry.org/docs/cli/#publish)
- [PyPI Trusted Publishers](https://docs.pypi.org/trusted-publishers/)
- [Test PyPI](https://test.pypi.org)
- [GitHub Environments](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment)
