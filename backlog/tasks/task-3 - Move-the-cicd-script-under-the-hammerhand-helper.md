---
id: TASK-3
title: Move the cicd script under the hammerhand helper
status: To Do
assignee: []
created_date: '2026-10-15 00:09'
labels:
  - ci
  - policy
dependencies: []
ordinal: 3000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Policy: one helper script is the entry point and CI calls `./hammerhand ci_*`. Today `cicd` is a second executable in the root that sources hammerhand, and the pipeline calls `bash ./cicd cicd_test`. Open question for David: move its functions into hammerhand as ci_* (they then show up in every unit's help too), or keep the logic in its own executable (e.g. tests/cluster) behind a thin `ci_test` wrapper. Not done yet because it can only be verified with a kind cluster (see the libvirt runner ticket).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The pipeline calls only ./hammerhand functions
- [ ] #2 README and AGENTS.md describe the new commands
<!-- AC:END -->
