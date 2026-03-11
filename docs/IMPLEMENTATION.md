




## Step 01 - Import GitHub repo into own public GitLab project + local project setup

### Create new gitlab project and import github upsteram / original repo into gitlab   

URL used: https://github.com/DataScientest/gitlab_devops_exams.git

Mirror repository left unchecked

Username and Password fields left empty

Gotcha: filling those optional credentials broke the import; leaving them empty made the public import work

### Git access setup

Existing GitLab SSH key was reused successfully

~~~bash
$ ssh -T git@gitlab.com
Welcome to GitLab, @<gitlab-username>!
~~~

### Local repo wiring: clone gitlab repo, verify origin + and add upstream pointing     

~~~bash
 
$ git clone git@gitlab.com:<gitlab-username>/fastapi-microservices-gitlab-ci-k-8-s.git
Cloning into 'fastapi-microservices-gitlab-ci-k-8-s'...
remote: Enumerating objects: 78, done.
remote: Total 78 (delta 0), reused 0 (delta 0), pack-reused 78 (from 1)
Receiving objects: 100% (78/78), 219.65 KiB | 1.15 MiB/s, done.
Resolving deltas: 100% (33/33), done.

$ cd fastapi-microservices-gitlab-ci-k-8-s
$ git remote -v
origin  git@gitlab.com:<gitlab-username>/fastapi-microservices-gitlab-ci-k-8-s.git (fetch)
origin  git@gitlab.com:<gitlab-username>/fastapi-microservices-gitlab-ci-k-8-s.git (push)

$ git branch --show-current
main

$ git remote add upstream https://github.com/DataScientest/gitlab_devops_exams.git
$ git remote -v
origin  git@gitlab.com:<gitlab-username>/fastapi-microservices-gitlab-ci-k-8-s.git (fetch)
origin  git@gitlab.com:<gitlab-username>/fastapi-microservices-gitlab-ci-k-8-s.git (push)
upstream        https://github.com/DataScientest/gitlab_devops_exams.git (fetch)
upstream        https://github.com/DataScientest/gitlab_devops_exams.git (push)

~~~

Result: We have a clean baseline: 
- original upstream GitHub repo imported to GitLab as `fastapi-microservices-gitlab-ci-k-8-s` 
- local clone works
- origin points to your GitLab repo
- upstream points to the DataScientest GitHub repo
- current branch is main


## Step 2 - smoke test 

### Create gitlab ci file for initial smoke test

> Info: A local shell runner was chosen for the exam workflow because the project needed direct access to locally installed tools and the existing Kubernetes-capable Ubuntu environment (whcih was all set upo in the previous excercises). An initial untagged pipeline ran on a GitLab-hosted shared runner instead, where Docker was unavailable. The fix was to assign the local project runner and target it explicitly via runner tags. GitLab notes that the shell executor runs jobs directly on the runner host and is less isolated, so this approach is best reserved for trusted projects on owned infrastructure

~~~yaml
# Purpose:
# - verify that GitLab can create and start a pipeline for this project
# - force the job onto the local Ubuntu shell runner
# - confirm that the expected repo checkout and structure are present
# - confirm that required local tools (Docker, Docker Compose, Python) are available
# - validate that docker-compose.yml parses successfully

stages:
  - smoke

smoke_check:
  stage: smoke

  # Important:
  # This tag must match the tag configured on the local project runner.
  # Based on the current runner view, the tag is assumed to be "gitlab".
  tags:
    - gitlab

  script:
    # Show execution context so we can prove which environment ran the job
    - echo "=== basic context ==="
    - whoami
    - pwd
    - git branch --show-current || true

    # Verify the expected repo structure is present
    # - test -f = fail if the path is not a regular file
    # - test -d = fail if the path is not a directory
    - echo "=== repo tree ==="
    - ls -la
    - test -f docker-compose.yml
    - test -d gateway
    - test -d users
    - test -d orders

    # Verify key tools needed for te3h next steps
    - echo "=== tool versions ==="
    - docker --version
    - docker compose version
    - python3 --version

    # Validate that Docker Compose can parse the project file
    # by writing the resolved config to a temporary file.
    # - test -s = fail if the file is missing or empty
    - echo "=== compose validation ==="
    - docker compose config > /tmp/compose-resolved.yml
    - test -s /tmp/compose-resolved.yml

    - echo "Smoke check passed on local shell runner."
~~~

Push file to gitlab to trigger pipeline 

### Evidence - initial CI smoke test passed on the local shell runner

This run confirmed that the pipeline executed on the intended local shell runner and that the project environment had access to Docker, Docker Compose, and Python before proceeding to later build and deployment steps.


![GitLab CI pipeline showing the successful smoke_check job](./evidence/[2026-03-11]-GitLab-CI-Successful-Smoke-Test-Pipeline.png)
*GitLab pipeline view showing the successful `smoke_check` job in the initial `smoke` stage.*


~~~bash
Preparing the "shell" executor
Using Shell (bash) executor...
Getting source from Git repository
Checking out ec9b6e0f as detached HEAD (ref is main)...
...
$ whoami
gitlab-runner
...
$ docker --version
Docker version 29.1.5, build 0e6fee6
...
$ docker compose version
Docker Compose version v5.0.2
...
$ python3 --version
Python 3.12.3
...
$ docker compose config > /tmp/compose-resolved.yml
$ test -s /tmp/compose-resolved.yml
...
$ echo "Smoke check passed on local shell runner."
Smoke check passed on local shell runner.
...
Job succeeded
~~~



## Sources

### Ste 2 / Initial smoke test (`.gitlab-ci.yml`) 
- [GitLab CI/CD YAML syntax reference](https://docs.gitlab.com/ci/yaml/)
- [GitLab Runner - Shell executor](https://docs.gitlab.com/runner/executors/shell/)
- [Bash Conditional Expressions](https://www.gnu.org/software/bash/manual/html_node/Bash-Conditional-Expressions.html)
- [GNU Coreutils - `test` invocation - Check file types and compare values](https://www.gnu.org/software/coreutils/manual/html_node/test-invocation.html)
- [Docker Docs - `docker compose config`](https://docs.docker.com/reference/cli/docker/compose/config/)