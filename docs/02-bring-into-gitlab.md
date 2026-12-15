# Task 02: bring this repository into the company GitLab project

Read [README.md](README.md) first. Its rules apply to this task.

## Goal

The company GitLab project for the runner has these files, on a branch named `igor-dev`, as one commit on top of what the project already has. No pipeline has started.

## Before you start, you need

- `<RUNNER_GITLAB_URL>`. Igor gives it in his message. If it is not there: STOP and ask.
- Task 01's report, accepted by Igor. Ask him.

## Steps

Start in the folder that holds `agent-factory` and `agent-factory-runner-upstream`.

### 1. Check the folders

```sh
pwd
ls -d agent-factory agent-factory-runner-upstream
ls -d agent-factory-runner
git -C agent-factory-runner-upstream rev-parse --short HEAD
```

Expected: the first `ls` prints both names. The second `ls` fails with `No such file or directory`. The last command prints a short code: `<SOURCE_COMMIT>`. Write it down.

If `agent-factory-runner` already exists: STOP and give Igor the output of `git -C agent-factory-runner remote -v` and `git -C agent-factory-runner status --short --branch`. Do not remove it.

### 2. Clone the company project

```sh
git clone <RUNNER_GITLAB_URL> agent-factory-runner
cd agent-factory-runner
pwd
git remote get-url origin
git ls-remote --heads origin
git config user.name
git config user.email
```

Expected: `pwd` ends in `agent-factory-runner`; the address is `<RUNNER_GITLAB_URL>`; Igor's name and his **company** email address.

- The clone fails: STOP and report the error.
- The address is the upstream repository or the service's project: STOP.
- `igor-dev` is in the list of branches: this task was already done, or someone else uses the branch. STOP.
- The name or address is empty or not a company address: STOP.

### 3. What is in the project now?

**If the list of branches was empty**, the project has no commits. Run this and go to step 5:

```sh
git checkout --orphan igor-dev
```

**If `main` is in the list:**

```sh
git checkout main
git ls-files
git checkout -b igor-dev
```

These files are the template the project was made from. They will be replaced, so there must be nothing in them anyone needs.

- Only names from this list are expected: `.gitlab-ci.yml`, `.gitignore`, `Dockerfile`, `README.md`, `main.py`, `requirements.txt`. If there is any other file: STOP and give Igor the list.

**If there are branches but no `main`:** STOP and give Igor the list.

### 4. Keep a copy of the template's pipeline file

```sh
mkdir ../agent-factory-runner-template-backup
git show main:.gitlab-ci.yml > ../agent-factory-runner-template-backup/.gitlab-ci.yml
cat ../agent-factory-runner-template-backup/.gitlab-ci.yml
git rm -r -q .
```

Keep the `cat` output for your report. If the template has no `.gitlab-ci.yml`, the second command fails with `does not exist in 'main'`: that is fine here, write it down and go on with `git rm -r -q .`.

### 5. Put the files in and commit

```sh
git -C ../agent-factory-runner-upstream archive HEAD | tar -x -C .
git add -A
git ls-files
```

Expected: exactly these files, in any order: `.gitlab-ci.yml`, `README.md`, and under `docs/`: `01-collect-facts.md`, `02-bring-into-gitlab.md`, `03-pipeline.md`, `04-first-deploy.md`, `05-updating.md`, `README.md`, `fallbacks.md`, `prompts.md`. If it differs: STOP.

The message must start with the words `Upstream snapshot`, exactly: task 05 looks for them.

```sh
git commit -q -m "Upstream snapshot: agent-factory-runner <SOURCE_COMMIT>"
git status --short --branch
git log --format='%an <%ae> %s'
```

Expected: no changed files; the first line of the log is `Upstream snapshot: ...` by Igor with his company address.

### 6. Push, without a pipeline

The pipeline file still has placeholders, so no pipeline may run. `-o ci.skip` tells GitLab not to start one.

```sh
git remote get-url origin
git push -o ci.skip -u origin igor-dev
```

The first command must print `<RUNNER_GITLAB_URL>`. If not: STOP, do not push. If the push is rejected: STOP and give Igor the full output. Do not force.

## Report

Tell Igor:

1. `<SOURCE_COMMIT>`.
2. The list of files the project had before (step 3), and the template's `.gitlab-ci.yml` (step 4).
3. The outputs of steps 5 and 6.
4. Anything that did not match what a step expected.

Then stop.
