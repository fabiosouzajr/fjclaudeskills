---
name: gen-docs  
description: Documentation generator. Automatically analyzes the module structure and generates README.md and DESIGN.md skeletons. Used when the user mentions generating documentation, creating a README, creating a DESIGN, a document skeleton, or a document template. Automatically triggered when a new module is created.

License: MIT

Compatibility: node>=18

User-invocable: true

Disable-model-invocation: false

Allowed-tools: Bash, Read, Write, Glob

Argument-hint: <module path> [--force]

---

# 📝 Documentation Level · Documentation Generator

## Core Principles

``` No documentation, no module. Documentation is a module's ID card. Modules without an ID card are not allowed to go live.

```

## Automatic Generation

Run the documentation generation script (cross-platform):

```bash

# Run in the skill directory
node scripts/doc_generator.js <module path>
node scripts/doc_generator.js <module path> --force # Force overwrite existing documentation
node scripts/doc_generator.js <module path> --json # JSON output

```

## Generated Content

### README.md Skeleton

Automatically generated README.md contains:

- **Module Name** — Extracted from directory name

- **Description** — Extracted from code documentation string (if any)

- **Feature List** — To be populated

- **Dependencies** — Extracted from requirements.txt/pyproject.toml

- **Usage Methods** — Basic template

- **API Overview** — List of classes and functions extracted from code

- **Directory Structure** — Automatically generated

### DESIGN.md Skeleton

The automatically generated DESIGN.md contains:

- **Design Overview** — Target and non-target templates

- **Architecture Design** — Architecture diagram placeholders

- **Core Components** — List of classes extracted from code

- **Design Decisions** — Decision record table template

- **Technology Selection** — Automatically detects languages ​​and dependencies

- **Trade-offs** — Known limitations and technical debt template

- **Security Considerations** — Threat model and security measures template

- **Change History** — Initial version record

## Intelligent Analysis

### Supported Languages

|
Language

|
Analysis Capabilities

|
|
------

|
----------

|
|
**Python
**
|
Classes, Functions, Docstrings, Dependencies

|
|
**Go
**
|
Directory Structure, Dependencies

|
|
**TypeScript
**
|
Directory Structure, Dependencies

|
|
**Rust
**
|
Directory Structure, Dependencies

|
|
**Others
**
|
Basic Directory Structure

|

### Extracted Information

- Module Name (Directory Name)

- Primary Programming Language

- List of Code Files

- Class and Function Definitions (Python)

- Docstring (Python)

- Dependency List

- Entry Point File

## Automatic Triggering Timing

|
Scenario

|
Triggering Condition

|
|
------

|
----------

|
|
Creating a New Module

| Module creation begins

|
|
Missing documentation

|
When missing documentation is detected for a module

|

## Usage flow

```text
1. Run doc_generator.js to generate the skeleton

2. Fill in the content marked with TODO tags

3. Supplement design decisions and rationale

4. Add usage examples

5. Run /verify-module to verify completeness

```

## Post-generation checklist

### README.md

- [ ] Fill in the module description

- [ ] Supplement the feature list

- [ ] Add usage examples

- [ ] Confirm complete dependencies

### DESIGN.md

- [ ] Define design goals

- [ ] Record design decisions

- [ ] Explain the rationale for technology selection

- [ ] List known limitations

---
