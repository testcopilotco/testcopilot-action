# TestCopilot GitHub Action

Analyze test code quality in your CI/CD pipeline.

## Quick Setup

Create `.github/workflows/test-quality.yml`:

```yaml
name: Test Quality
on: [push, pull_request]

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4  # Required: checks out your code
      - uses: testcopilotco/testcopilot/.github/actions/scan@v0
        with:
          threshold: 75
```

Commit and push. Done!

## What it does

- Scans test files for quality issues
- Gives score (0-100) and grade (A-F)  
- Fails build if below threshold
- Generates reports

## Options

| Input | Description | Default |
|-------|-------------|---------|
| `threshold` | Score needed to pass (0-100) | `70` |
| `working-directory` | Folder to scan | `.` |
| `json-output` | JSON report filename | `testcopilot-report.json` |
| `markdown-output` | Markdown report filename | `testcopilot-summary.md` |
| `fail-on-threshold` | Fail build if below threshold | `true` |
| `max-files` | Max helper files to analyze | `1000` |
| `cross-file-depth` | Max search depth for dependencies | `10` |

## Alternative: Environment Variables

Instead of using `with:` inputs, you can set environment variables:

| Environment Variable | Input Equivalent | Default if not set |
|---------------------|------------------|-------------------|
| `TESTCOPILOT_THRESHOLD` | `threshold` | `70` |
| `TESTCOPILOT_JSON_OUTPUT` | `json-output` | `testcopilot-report.json` |
| `TESTCOPILOT_MARKDOWN_OUTPUT` | `markdown-output` | `testcopilot-summary.md` |
| `TESTCOPILOT_MAX_FILES` | `max-files` | `1000` |
| `TESTCOPILOT_CROSS_FILE_DEPTH` | `cross-file-depth` | `10` |

**Example:**
```yaml
- uses: actions/checkout@v4
- uses: testcopilotco/testcopilot/.github/actions/scan@v0
  env:
    TESTCOPILOT_THRESHOLD: "85"
    TESTCOPILOT_MAX_FILES: "500"
```

## Setup Examples

### 1. Basic Quality Gate
```yaml
steps:
  - uses: actions/checkout@v4
  - uses: testcopilotco/testcopilot/.github/actions/scan@v0
    with:
      threshold: 80  # Require B+ grade
```

### 2. Scan Specific Folder
```yaml
steps:
  - uses: actions/checkout@v4
  - uses: testcopilotco/testcopilot/.github/actions/scan@v0
    with:
      working-directory: './tests'  # Only scan this folder
      threshold: 75
```

### 3. Monitor Mode (Don't Fail Build)
```yaml
steps:
  - uses: actions/checkout@v4
  - uses: testcopilotco/testcopilot/.github/actions/scan@v0
    with:
      fail-on-threshold: false  # Just report, don't fail
      threshold: 50
```

### 4. Custom Reports + Environment Variables
```yaml
steps:
  - uses: actions/checkout@v4
  - uses: testcopilotco/testcopilot/.github/actions/scan@v0
    with:
      threshold: 80
    env:
      TESTCOPILOT_JSON_OUTPUT: 'reports/quality.json'
      TESTCOPILOT_MARKDOWN_OUTPUT: 'reports/summary.md'
      TESTCOPILOT_MAX_FILES: '500'
```

## Troubleshooting

- **"CLI not found"** → Action auto-installs, wait a few seconds
- **"No files found"** → Check `working-directory` path
- **"Directory not found"** → Ensure `working-directory` exists
- **Build fails** → Lower `threshold` or set `fail-on-threshold: false`

[Report issues](https://github.com/ishields2/testcopilot/issues) • [Documentation](https://testcopilot.com/docs)
