---
id: TASK-1
title: Set up a libvirt runner in GitLab for the cicd test
status: To Do
assignee: []
created_date: '2026-10-15 00:09'
labels:
  - ci
dependencies: []
ordinal: 1000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The current Docker runner can not start a kind cluster inside the job container, so `./cicd cicd_test` does not pass in the pipeline. With a VM (libvirt) executor the job gets its own kernel and Docker, and the run_cicd_test job of .gitlab-ci.yml can stay as it is apart from the runner tag. Until then the test is run by hand in `./cicd cicd_launch_tmp_container`.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A GitLab runner with the libvirt executor is registered for this project
- [ ] #2 run_cicd_test runs on it and passes on master
<!-- AC:END -->
