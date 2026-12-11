# AirshipsConquer – Blueprint Manager

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-1d4ed8?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-dc2626?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0891b2?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-0d9488?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0284c7?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
</div>

## Overview

AirshipsConquer‑Blueprint‑Manager (ACBM) is a robust, extensible tool designed to streamline the creation, organization, and deployment of blueprint files for the **Airships Conquer** simulation platform. Whether you are a solo developer prototyping new vessel designs, a studio pipeline engineer coordinating dozens of assets across multiple teams, or an enthusiast contributing community‑driven content, ACBM provides a consistent, scriptable workflow that reduces manual bookkeeping, eliminates version‑control friction, and enforces best‑practice naming conventions.

The project is written in modern Python (≥3.9) and follows a clean, modular architecture that separates core logic, I/O handling, validation, and presentation layers. This separation makes it straightforward to embed ACBM into larger build pipelines, CI/CD systems, or even GUI front‑ends, while still preserving a powerful command‑line interface (CLI) for day‑to‑day usage.

Key design goals include:

* **Reliability** – deterministic processing, atomic file writes, and comprehensive validation to prevent corrupted or malformed blueprints from reaching the game engine.
* **Scalability** – support for thousands of blueprint definitions without performance degradation, thanks to lazy loading and efficient indexing.
* **Extensibility** – plug‑in architecture that lets developers add custom validators, exporters, or post‑processing steps without touching the core code base.
* **Transparency** – detailed logs, reproducible runs, and deterministic output hashes that make debugging and audit trails trivial.

The following sections walk you through the main capabilities, configuration options, usage patterns, and common troubleshooting scenarios.

---

## Key Features

- **Unified Blueprint Repository**
 - Centralised directory layout that groups blueprints by category, version, and author.
 - Automatic discovery of new files using configurable glob patterns.

- **Schema‑Driven Validation**
 - JSON‑Schema (or YAML‑Schema) definitions enforce required fields, data types, and value ranges.
 - Custom validator plug‑ins for domain‑specific constraints such as aerodynamic limits or resource caps.

- **Version Management**
 - Semantic versioning (MAJOR.MINOR.PATCH) is parsed from file metadata and used to generate changelogs automatically.
 - Conflict detection when two blueprints share the same identifier but diverge in content.

- **Batch Operations**
 - Bulk renaming, re‑categorisation, and metadata injection across entire collections with a single command.
 - Parallel processing using Python’s `concurrent.futures` to maximise CPU utilisation on multi‑core machines.

- **Export Formats**
 - Native `.acbp` (Airships Conquer Blueprint) binary format.
 - Human‑readable JSON/YAML for version control diffs.
 - Optional compressed archive (`.zip`) for distribution to end‑users or mod‑pack maintainers.

- **Integration Hooks**
 - Pre‑commit hook scripts that run validation before changes are accepted into Git.
 - CI/CD step templates for Jenkins, GitHub Actions, or GitLab CI that generate release artefacts automatically.

- **Extensible Plug‑in System**
 - Plug‑ins are discovered via entry points (`acbm.plugins.*`) and can register new commands, validators, or exporters.
 - Example plug‑ins included: *AerodynamicsChecker*, *ResourceBalanceOptimizer*, and *LocalizationInjector*.

- **Comprehensive Logging & Reporting**
 - Structured JSON logs that can be consumed by log aggregation tools.
 - Summary reports (Markdown or HTML) summarising validation results, changed files, and generated artefacts.

- **Cross‑Platform Compatibility**
 - Tested on Windows 10/11, macOS 12+, and major Linux distributions (Ubuntu, Fedora, Arch).
 - No external binary dependencies; pure‑Python ensures easy installation via `pip`.

---

## Configuration

ACBM relies on a single YAML configuration file named `acbm.yml` placed at the repository root. The file is parsed on startup and governs discovery, validation, and export behaviour. Below is a commented example that illustrates all supported sections.

```yaml
# acbm.yml – Global configuration for AirshipsConquer Blueprint Manager

# ----------------------------------------------------------------------
# 1. General settings
# ----------------------------------------------------------------------
general:
 # Root directory that contains all blueprint source files.
 # Relative to the location of this config file.
 source_root: "blueprints/"

 # Destination directory for generated artefacts.
 output_root: "dist/"

 # Default language for localisation strings (if applicable).
 default_locale: "en_US"

 # Enable or disable coloured console output.
 colour_output: true

# ----------------------------------------------------------------------
# 2. Discovery rules
# ----------------------------------------------------------------------
discovery:
 # Glob patterns (relative to source_root) that identify blueprint files.
 # Multiple patterns can be supplied; they are evaluated in order.
 include:
    - "**/*.acbp.json"
    - "**/*.acbp.yaml"

 # Patterns to explicitly exclude from processing.
 exclude:
    - "**/drafts/**"
    - "**/*.bak"

# ----------------------------------------------------------------------
# 3. Validation settings
# ----------------------------------------------------------------------
validation:
 # Path to the JSON‑Schema file that defines the canonical blueprint schema.
 schema_path: "schemas/blueprint-schema.json"

 # List of plug‑in validators to run after schema validation.
 plugins:
    - "AerodynamicsChecker"
    - "ResourceBalanceOptimizer"

 # Fail fast on first error (true) or collect all errors before exiting (false).
 fail_fast: false

# ----------------------------------------------------------------------
# 4. Export options
# ----------------------------------------------------------------------
export:
 # Primary export format – one of: "binary", "json", "yaml", "zip".
 primary_format: "binary"

 # Additional formats to generate alongside the primary.
 additional_formats:
    - "json"
    - "zip"

 # Compression level for zip archives (0‑9, where 9 is maximum compression).
 zip_compression: 6

# ----------------------------------------------------------------------
# 5. Logging
# ----------------------------------------------------------------------
logging:
 # Minimum log level – one of: "DEBUG", "INFO", "WARNING", "ERROR", "CRITICAL".
 level: "INFO"

 # Path to a file where logs should be written. If omitted, logs go to stdout.
 file: "logs/acbm.log"

 # Rotate log files after they reach this size (in bytes).
 rotate_after: 10485760 # 10 MiB

# ----------------------------------------------------------------------
# 6. Plug‑in configuration (optional)
# ----------------------------------------------------------------------
plugins:
 AerodynamicsChecker:
    max_lift_coefficient: 2.5
    min_drag_coefficient: 0.1

 ResourceBalanceOptimizer:
    max_fuel: 5000
    max_crew: 20
```

### Configuration Tips

| Tip | Description |
|-----|-------------|
| **Keep schemas versioned** | Store each schema file under `schemas/` with a semantic version in its filename (e.g., `blueprint-schema-v1.2.json`). Reference the exact version you intend to enforce. |
| **Separate environment configs** | For CI pipelines you may want a minimal config (`acbm.ci.yml`) that disables colour output and writes logs to a temporary location. Pass `--config acbm.ci.yml` to the CLI to override the default. |
| **Leverage plug‑in defaults** | If a plug‑in does not require custom parameters, you can omit its section under `plugins`. The plug‑in will fall back to its built‑in defaults. |
| **Use absolute paths only when necessary** | Relative paths keep the repository portable. Absolute paths are useful for shared artefact stores, but they reduce reproducibility across machines. |
| **Validate the config itself** | Run `acbm validate-config` to ensure the YAML syntax is correct and all referenced files exist before processing blueprints. |

---