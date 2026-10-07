# TODO

- Set up a libvirt (VM) runner in GitLab for this project. The current Docker runner can not
  start a kind cluster inside the job container, so `./cicd cicd_test` does not pass in the
  pipeline. With a VM executor the job gets its own kernel and Docker, and `.gitlab-ci.yml` can
  stay as it is apart from the runner tag.
- The test only checks that the sample URLs answer after a deploy. Make it a proper test: assert
  on the content of the responses and wait for rollouts instead of curling right after the deploy.
