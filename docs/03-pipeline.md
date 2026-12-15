# Task 03: the pipeline file

Read [README.md](README.md) first. Its rules apply to this task.

> **What is a guess in this file:** that the shared build job is named `kaniko`, that nothing in the pipeline needs it, and that no other variable is required. Task 01's report says whether each is true. Where it says otherwise, this task stops.

## Goal

`.gitlab-ci.yml` in `<RUNNER_FOLDER>` has the company's values in place of every placeholder. It is pushed to `igor-dev`, and GitLab says it is valid. Nothing is deployed yet: the file starts a pipeline only when it is given a `SERVICE_VERSION`.

## Before you start, you need

Task 01's report. Ask Igor to paste its first table and the part about step 2 (the table of jobs). Then:

- If A, B, C, E or F in the table is not `yes`: STOP. The design does not fit, and Igor has to bring corrected files first ([fallbacks.md](fallbacks.md) is for him, not for you).
- If D or G is not `yes`: go on. It matters for a later task. Say so in your report.
- If H is not `yes`: STOP, and give Igor the names of the jobs that block.
- If the build job is not named exactly `kaniko`: STOP.

## Steps

### 1. Check the folder

```sh
cd <RUNNER_FOLDER>
pwd
git remote get-url origin
git status --short --branch
git pull --ff-only origin igor-dev
```

Expected: the folder `agent-factory-runner`, `<RUNNER_GITLAB_URL>`, the branch `igor-dev`, no changed files. If not: STOP.

### 2. Print the service's file

```sh
git -C ../agent-factory fetch origin igor-dev
git -C ../agent-factory show origin/igor-dev:.gitlab-ci.yml
```

This file is **the service's file**. You copy from it. You do not change it.

### 3. The include block

In **our** `.gitlab-ci.yml`, replace the whole `include:` block (the line `include:` and the three lines below it that hold placeholders) by the whole `include:` block of the service's file, exactly as it is there. Keep the comment above it.

If the service's `include:` block has an entry with `local:`: STOP. That file is only in the service's project.

### 4. Three values

In our `variables:` block, replace these placeholders by the value the same variable has in the service's file. Keep the quotes.

| Placeholder        | Copy the value of |
| ------------------ | ----------------- |
| `<TLA>`            | `TLA`             |
| `<REGISTRY>`       | `REGISTRY`        |
| `<RELEASE_BRANCH>` | `RELEASE_BRANCH`  |

If the service's file does not set one of them: STOP and say which.

Do **not** change `APPNAME`, `appVersion`, `SERVICE_VERSION` or `CS_IMAGE`.

### 5. Compare the rest of the variables

Make a list of the variables that the service's file sets and ours does not (for example `IMAGE`, `IMAGE_NAME`, `DOCKERFILE`, `DOCKERTAG`). Look each of them up in step 4, question 2 of task 01's report.

- It is used **only** by the build job: leave it out. Nothing is built here.
- It is used by the package job or a deploy job, or you are not sure: STOP. Give Igor the variable, its value in the service's file, and the lines that use it. Do not add it yourself.

### 6. Check the file

```sh
grep -n "<[A-Z_]*>" .gitlab-ci.yml
grep -n "APPNAME\|CS_IMAGE\|appVersion" .gitlab-ci.yml
git diff --stat
git diff
```

Expected:

- The first command prints only comment lines (they start with `#`). Any other line: a placeholder is left. Go back to the step for it.
- The second shows `APPNAME: "codi-boxes-runner"`, `appVersion: "1-0-${CI_PIPELINE_IID}"` and `CS_IMAGE: "${REGISTRY}/${TLA}/agent-factory:${SERVICE_VERSION}"`, and the line of the `workflow:` rule.
- The diff changes one file, and in it only the `include:` block and the three values.

Work out by hand what `CS_IMAGE` becomes when `SERVICE_VERSION` is `1-0-57`, and what the service's own `CS_IMAGE` becomes when its pipeline's number is 57. Write both down. They must be **the same text**. If not: STOP.

### 7. Commit and push

```sh
git add .gitlab-ci.yml
git commit -m "Pipeline: the company's values"
git remote get-url origin
git push origin igor-dev
```

The address must be `<RUNNER_GITLAB_URL>`. This push has no `-o ci.skip`, on purpose: it shows that a plain push starts nothing.

### 8. Ask Igor to look at two screens

1. Build > Pipelines in the runner's project. Expected: **no** new pipeline. If one started: ask him to cancel it at once, and STOP.
2. Build > Pipeline editor, branch `igor-dev`, the tab "Validate" or the message above the editor, and the tab "Full configuration". Ask him to paste the message, and from "Full configuration" the blocks of `variables:`, `workflow:`, the build job, the package job and the deploy jobs.

| What it shows                                         | What to do                                                                                                               |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| The file is valid                                     | Compare the blocks with our file: `APPNAME` is ours, the build job has `when: never`, the rule is ours. Go to the report |
| `Pipeline filtered out by workflow rules` or similar  | Expected when the check pretends there was a push. Go to the report                                                      |
| `job needs "kaniko" job, but "kaniko" does not exist` | Something needs the build job. Report the full message. STOP                                                             |
| A project or file of the `include:` was not found     | Igor may not be allowed to read it from this project. Report the full message. STOP                                      |
| Anything else                                         | Report the full message. STOP                                                                                            |

## Report

Tell Igor:

1. The diff as committed.
2. The list of step 5.
3. The two texts of step 6.
4. What step 8 showed, with the pasted blocks.

Then stop.
