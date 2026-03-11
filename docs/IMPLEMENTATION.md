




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

### Create gitlab ci fiel for initial smoke test

# Purpose:
# - verify that GitLab can create a pipeline for this project
# - verify that the assigned runner actually picks up jobs
# - verify that checkout worked and the expected repo structure exists
# - verify that core local tools are available on the runner host

~~~yaml
# Purpose:
# - verify that GitLab can create a pipeline for this project
# - verify that the assigned runner actually picks up jobs
# - verify that checkout worked and the expected repo structure exists
# - verify that core local tools are available on the runner host

stages:
  - smoke

smoke_check:
  stage: smoke
  script:
    # Show basic execution context
    - echo "=== basic context ==="
    - whoami
    - pwd
    - git branch --show-current || true

    # Verify the expected exam repo structure is present
    - echo "=== repo tree ==="
    - ls -la
    - test -f docker-compose.yml
    - test -d gateway
    - test -d users
    - test -d orders

    # Verify key tools that we will need later
    - echo "=== tool versions ==="
    - docker --version
    - docker compose version
    - python3 --version

    # Validate that docker compose can parse the project file
    - echo "=== compose validation ==="
    - docker compose config > /tmp/compose-resolved.yml
    - test -s /tmp/compose-resolved.yml

    - echo "Smoke check passed."
~~~