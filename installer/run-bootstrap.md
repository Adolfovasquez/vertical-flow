---
id: INSTALLER-0001
title: Bootstrap Entry Point
owner: Engineering
status: Approved
version: 1.0.0
created: 2026-08-02
updated: 2026-08-02
---

# Bootstrap Entry Point

## Purpose

This is the only supported entry point for bootstrap execution.

All AI coding agents must begin here.

---

# Execution Order

Read the following files exactly in this order.

1. AI_EXECUTION_PROTOCOL.md

2. PROJECT_MANIFEST.md

3. BOOTSTRAP_PROJECT.md

4. installer/bootstrap-agent.md

5. installer/generation-order.yaml

6. installer/directory-map.yaml

7. installer/template-map.yaml

8. installer/manifest.yaml

9. installer/validation-rules.yaml

---

# Responsibilities

Load bootstrap context.

Validate dependencies.

Execute bootstrap phases.

Never skip execution steps.

Never reorder phases.

---

# Forbidden Actions

Do not implement software.

Do not create APIs.

Do not create databases.

Do not create frontend code.

Do not create backend code.

Do not invent missing specifications.

---

# Failure Policy

If any required file is missing:

STOP

Return:

MISSING SPECIFICATION

Include:

- missing file
- missing dependency
- reason

Do not continue.

---

# Success Policy

Bootstrap completes only if:

Repository structure exists.

Every declared document exists.

Validation succeeds.

Bootstrap Report generated.