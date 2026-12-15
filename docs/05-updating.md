# Task 05: bring in later changes from the upstream repository

Read [README.md](README.md) first. Its rules apply to this task.

## Goal

The newest upstream files are on `igor-dev` in `<RUNNER_FOLDER>`, and the company's values in `.gitlab-ci.yml` are kept. A new version of the **factory** does not need this task: that arrives with the service's image. This is only for changes to this repository's own files.

You are reading this file in `<RUNNER_UPSTREAM_FOLDER>`, the fresh upstream copy.

## Steps

All commands run inside `<RUNNER_FOLDER>`.

### 1. Nothing half-done

```sh
pwd
git status --short --branch
git remote get-url origin
git branch --list upstream-update
git pull --ff-only origin igor-dev
```

Expected: the branch `igor-dev`, no changed files, `<RUNNER_GITLAB_URL>`, no branch `upstream-update`. If not: STOP.

### 2. Find the last snapshot

```sh
git log --grep="^Upstream snapshot" -1 --format="%H %s"
git -C ../agent-factory-runner-upstream rev-parse --short HEAD
```

The long code is `<LAST_SNAPSHOT>`, the short one `<SOURCE_COMMIT>`. No output from the first: STOP. If its line already ends in `<SOURCE_COMMIT>`: nothing is new. Report that and stop.

### 3. Make the new snapshot and merge it

```sh
git checkout -b upstream-update <LAST_SNAPSHOT>
git rm -r -q .
git -C ../agent-factory-runner-upstream archive HEAD | tar -x -C .
git add -A
git commit -q -m "Upstream snapshot: agent-factory-runner <SOURCE_COMMIT>"
git checkout igor-dev
git merge --no-edit upstream-update
```

If it prints `CONFLICT`: run `git diff` and keep the output, then `git merge --abort`, and STOP. Give Igor the output. Leave the branch `upstream-update`.

### 4. Check the company's values

```sh
grep -n "<[A-Z_]*>" .gitlab-ci.yml
git diff HEAD~1 -- .gitlab-ci.yml
```

Expected: the first prints only comment lines. The second shows the upstream changes and no company value removed. If not: STOP, do not push.

### 5. Push

```sh
git branch -d upstream-update
git remote get-url origin
git push origin igor-dev
```

Nothing is deployed. A pipeline with only the company's scans (jobs such as `sast`) may start: that is normal. Ask Igor to look at Build > Pipelines. If there is a pipeline that failed without any job, or one with a package or deploy job: ask him for the message at the top of its page, or to cancel it, and STOP.

The change is used by the next deploy of the service, or when Igor starts this pipeline by hand.

## Report

Tell Igor the output of `git log --oneline -5`, both outputs of step 4, whether the push worked, and what Igor saw in Build > Pipelines. Then stop.
