# PR Test Coverage Analyzer — Agency Plugin

An Agency plugin that analyzes Azure DevOps pull requests for test coverage gaps. It fetches PR details, diff, review comments, linked test suites, L0 unit tests, and manual test cases — then generates a comprehensive coverage report.

## What It Does

1. **Fetches PR data** — title, description, file changes, review comments
2. **Identifies L0/L1 tests** — maps source files to their test counterparts in the diff
3. **Finds manual test cases** — from linked test suites or work items
4. **Analyzes gaps** — what's covered, what's missing, what's high risk
5. **Suggests new tests** — actionable test case suggestions based on actual code changes
6. **Comments on PR** — optionally posts the report as a PR comment

## Install

```bash
# From GitHub (public repo)
agency plugin install github:sudhakumari/pr-test-coverage-plugin

# From local folder
agency plugin install local:C:\Users\sudhakumari\pr-test-coverage-plugin
```

## Usage

```bash
# Run the agent
agency copilot --agent pr-test-coverage:pr-test-coverage

# Then ask:
# "Analyze test coverage for PR #916147"
# "What manual test cases are missing for PR #914650?"
# "Check PR #916147 against test suite 12345 in test plan 67890"
# "Generate a test coverage report and comment it on the PR"
```

## Structure

```
pr-test-coverage-plugin/
├── .claude-plugin/
│   └── plugin.json          ← Plugin metadata
├── agents/
│   └── pr-test-coverage.md  ← Agent (MCP config + instructions)
└── README.md
```

## Requirements

- [Agency CLI](https://aka.ms/agency) installed
- Azure DevOps access (via `az cli` login)
- ADO MCP server (bundled with Agency)

## License

MIT
