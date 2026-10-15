---
id: TASK-2
title: Make the cicd test check more than reachable URLs
status: To Do
assignee: []
created_date: '2026-10-15 00:09'
labels:
  - ci
  - test
dependencies: []
ordinal: 2000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
cicd_test_deploy_samples only checks that the sample URLs answer after a deploy (apps/supabase check already waits for its rollout). It should assert on the content of the responses and wait for rollouts instead of curling right after the deploy.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Each sample deployment is waited for before it is checked
- [ ] #2 Each check asserts on response content, not only on the status code
<!-- AC:END -->
