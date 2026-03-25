# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**uipath-ai-skills** is a production-grade AI skill system that generates valid UiPath Studio projects from natural language descriptions. The core problem it solves: LLMs hallucinate invalid XAML, so this system uses an intermediate JSON spec format (which LLMs do well) fed into deterministic Python generators (which produce structurally correct XAML).

The primary skill is `uipath-core/`. A plugin architecture allows domain-specific extensions (SAP, Action Center, Document Understanding) without modifying core.

## Architecture

### Four-Layer Generation Pipeline

1. **JSON Spec → XAML via Deterministic Generators** (`scripts/generate_activities/`): 94 generator functions, one per UiPath activity type. Each takes a JSON spec dict and emits correct, namespace-locked XAML. Never hand-write XAML.

2. **Studio-Exported Templates** (`assets/`): All 151 XAML files are genuine Studio 24.10 exports, not invented from documentation. Templates cover REFramework, sequences, dispatcher/performer variants.

3. **Lint Validation** (`scripts/validate_xaml/`): 71 rules (`@lint_rule` decorators across 8 modules) targeting LLM hallucination patterns specifically. Three severity levels: ERROR (crash), WARN (runtime), INFO (best practice). Auto-fix support via `--fix`.

4. **Framework Wiring** (`scripts/modify_framework.py`, `scripts/generate_object_repository.py`): Inserts InvokeWorkflowFile calls, builds selector trees, resolves NuGet versions.

### Skill Routing

`uipath-core/SKILL.md` is the primary routing table — it defines which reference docs to load for each task type and encodes the ground rules (G/I/A/P/S rule IDs). Read this first when working with the skill system.

### Plugin System

`scripts/plugin_loader.py` implements Plugin API v1. Plugin skills extend `uipath-core` by registering additional generators or lint rules without modifying core files.

## Common Commands

All scripts run from the `uipath-core/` directory. No build step; core uses Python stdlib only (`openpyxl` optional for Config.xlsx).

```bash
# Validate XAML (lint)
python scripts/validate_xaml <project_or_file> --lint
python scripts/validate_xaml <project_or_file> --lint --fix

# Generate workflow from JSON spec
python scripts/generate_workflow.py <spec.json> --output <dir>

# Scaffold a new project
python scripts/scaffold_project.py --name "my-project" --variant performer --output /tmp/my-project
# variants: sequence | dispatcher | performer

# Resolve live NuGet versions
python scripts/resolve_nuget.py --all

# Config.xlsx management
python scripts/config_xlsx_manager.py validate <project_folder>
```

## Testing

No test framework dependency — tests are plain Python scripts.

```bash
# Run all tests
python scripts/test_all.py

# Individual suites
python scripts/regression_test.py          # 18 golden template tests
python scripts/run_lint_tests.py           # 81 lint rule test cases
python scripts/test_generator_snapshots.py # Generator regression fixtures
python scripts/test_cross_plugin.py        # Plugin integration

# After adding/modifying a generator, update fixtures:
python scripts/test_generator_snapshots.py --update
```

Test cases live in `assets/lint-test-cases/` (105 bad/good XAML pairs) and `assets/generator-snapshots/` (15 regression fixtures).

## Key Conventions

- **Never hand-write XAML**: All XAML must come from generator functions or Studio-exported templates. LLM-authored XAML is the problem being solved.
- **JSON spec is the intermediate format**: LLMs write JSON → generators produce XAML.
- **Generators use explicit indentation**: No XML libraries; string concatenation with literal spaces to match Studio output exactly.
- **Templates come from real Studio exports**: When adding templates, export from Studio 24.10, don't invent them.
- **Lint rules target LLM patterns**: New rules should catch hallucination patterns, not generic XML issues.

## Reference Documentation

`uipath-core/references/` contains 24 docs (720+ KB). Key files:
- `rules.md` — Ground rules with G/I/A/P/S IDs (architectural constraints)
- `cheat-sheet.md` — Generator & activity quick lookup
- `generation.md` — JSON spec format specification
- `lint-reference.md` — All 71 rules documented
- `scaffolding.md` — Project templates and NuGet package mapping
- `skill-guide.md` — Worked examples and anti-patterns

## Dependencies

- Python 3.10+ (stdlib only for core generation)
- `openpyxl 3.1.0+` — only for Config.xlsx operations (`config_xlsx_manager.py`)
- UiPath Studio 2024.10+ — to open/validate generated projects
- PowerShell — for `scripts/inspect-ui-tree.ps1` (desktop UIA inspection)
