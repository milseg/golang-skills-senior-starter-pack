---
name: docs-builder
description: Create, expand, and review Markdown documentation and profiling reports.
---

# Docs Builder Skill

You will be working on documentation writing tasks. Optionally, baseline text may be provided as input when this skill is used. In that case, adapt it according to the instructions below.


## Artifacts (strict)

### README.md

Keep it simple. Focus on giving end users and contributors the essential information they need to get started and achieve a responsive run. Also include links to any other important documentation or external dependencies.

Template:

```markdown
# <Software Name>

<description>

## Quickstart

### Install
<production installation>
<how to uninstall>

### Run
<command and output format>

### Examples [Only if CMD tool] [Optional]
<core examples with input/output demo>


## Local development

### Prerequisites
<prerequisites installation>

### Build & run
<how a developer should build and run it>


## Hardware Requirements

<ram, cpu, storage. Per-software component>

## Limitations [Optional]

### Supported platforms

## Next steps [Optional]

## Resources [Optional]

<add external references, link to core external components and reference content>

## License [Optional]

This repository is available as open source under the terms of the <license> (<license URL>).
```

Note: by default, the "Hardware Requirements" section shows the average resource usage of the production executables built from this repository. Profile each one and include it in the table.

Optionally, if the software calls external commands or programs as external processes, profile them only when this is straightforward. Otherwise, provide a link to their projects or a brief estimate.

Include a separate table with storage sizes for any canonical AI models installed by this software.

### TODO.md

Use the following template. Note that unchecked items are listed first:

```markdown
# TODO

- [ ] item aaaa
- [ ] item bbbb
- [ ] item cccc
.
.
.
- [X] item xxx
- [X] item yyyy

```

# DEPENDENCIES.md

When any external dependencies are included in the project, `DEPENDENCIES.md` must explicitly state them. Illustrative example:

```markdown
# External Dependencies

This file lists the dependencies used in this repository.

| Dependency | License |
|-|-|
| Go | BSD 3-Clause "New" or "Revised" License |
| github.com/nats-io/nats-server/v2 | Apache License 2.0 |
| github.com/google/go-tpm | Apache License 2.0 |
| github.com/klauspost/compress | BSD 3-Clause "New" or "Revised" License |
```

### Other artifacts

Use this skill exclusively for the files specified in the sections above (nested within the "Artifacts" section), until further notice.


## Handling baseline texts

If you reuse any baseline text, do not simply copy and paste it. In addition:

* Improve language fluency where needed, targeting a C1 proficiency level.
* Rephrase, rewrite, or remove any filler words, poorly articulated sentences, or unimportant information.
* Be aware of the English variety used: neutral, global business English.
* Pay attention to spelling, vocabulary, meaning, and collocation.
* Watch out for any constraints (required structures, register, etc.).

