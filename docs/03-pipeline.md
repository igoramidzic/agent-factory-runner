# Task 03: the pipeline file

Read [README.md](README.md) first. Its rules apply to this task.

## Goal

`.gitlab-ci.yml` in `<RUNNER_FOLDER>` has the company's values in place of every placeholder. It is pushed to `igor-dev`, and GitLab says it is valid. Nothing is deployed yet: the file starts a pipeline only when it is given a `SERVICE_VERSION`.

## Before you start, you need

These six values. Igor gives them in his message: `<TEMPLATES_PROJECT>`, `<PIPELINE_FILE>`, `<PACKAGE_JOB>`, `<FIRST_DEPLOY_JOB>`, `<ENV_VARIABLE>`, `<FIRST_ENV>`. If one is missing: STOP and ask. The seventh, `<REGISTRY>`, you look up in step 2.

## Steps

### 1. Check the folder

```sh
cd <RUNNER_FOLDER>
pwd
git remote get-url origin
git status --short --branch
git pull --ff-only origin igor-dev
```

Expected: the folder `codi-boxes-runner`, `<RUNNER_GITLAB_URL>`, the branch `igor-dev`, no changed files. If not: STOP.

### 2. Check the values

```sh
git -C ../agent-factory fetch origin igor-dev
git -C ../agent-factory show origin/igor-dev:.gitlab-ci.yml
grep -n "^<PACKAGE_JOB>:\|^<FIRST_DEPLOY_JOB>:\|<ENV_VARIABLE>\|^stages:\|^default:" ../cicd_templates/<PIPELINE_FILE>
```

The second command prints **the service's file**. You copy from it. You do not change it.

- `<REGISTRY>` is the value of `REGISTRY` in the service's file.
- The service's `include:` has an entry with `<TEMPLATES_PROJECT>`, and `<PIPELINE_FILE>` is one of its files. If not: STOP. If that entry also has a `ref:` line, write it down: step 3 needs it.
- The last command prints a line for each of the two jobs and several lines with `<ENV_VARIABLE>`. If one of the three is not there: STOP and show Igor the output.

### 3. Fill in the file

In **our** `.gitlab-ci.yml`, replace each placeholder by its value. Keep quotes, spaces and everything around them.

| Placeholder           | Where it is                                                            |
| --------------------- | ---------------------------------------------------------------------- |
| `<TEMPLATES_PROJECT>` | `include:`                                                             |
| `<PIPELINE_FILE>`     | `include:`                                                             |
| `<REGISTRY>`          | `variables:`                                                           |
| `<PACKAGE_JOB>`       | At the end of the file, at the start of a line. The `:` after it stays |
| `<FIRST_DEPLOY_JOB>`  | At the end of the file, at the start of a line. The `:` after it stays |
| `<ENV_VARIABLE>`      | The last line. The `$` in front of it stays                            |
| `<FIRST_ENV>`         | The last line. The `\b` in front of it and the `/` after it stay       |

Only if the service's entry had a `ref:` line: add the same line below `project:`.

Do not add the service's other included files. They build an image, or start deploys by themselves.

### 4. Check the file

```sh
grep -n "<[A-Z_]*>" .gitlab-ci.yml
grep -n "APPNAME\|CS_IMAGE\|DOCKERFILE\|IMAGE:" .gitlab-ci.yml
tail -n 8 .gitlab-ci.yml
git diff --stat
git diff
```

Expected:

- The first command prints only a comment line (it starts with `#`). Any other line: a placeholder is left.
- The second shows `APPNAME: "codi-boxes-runner"`, `IMAGE: "agent-factory"`, `DOCKERFILE: "Dockerfile"` and `CS_IMAGE: "${REGISTRY}/${TLA}/${IMAGE}:${SERVICE_VERSION}"`.
- The diff changes one file, and only the lines that had a placeholder.

Work out by hand what `CS_IMAGE` becomes when `SERVICE_VERSION` is `1-0-57`, and what the service's own `CS_IMAGE` becomes when its pipeline's number is 57. Write both down. They must be **the same text**. If not: STOP.

### 5. Commit and push

```sh
git add .gitlab-ci.yml
git commit -m "Pipeline: the company's values"
git remote get-url origin
git push origin igor-dev
```

The address must be `<RUNNER_GITLAB_URL>`. This push has no `-o ci.skip`, on purpose: it shows that a plain push deploys nothing.

### 6. Ask Igor to look at two screens

1. Build > Pipelines in the runner's project. Expected: no new pipeline, or one with **only the company's scans** (jobs such as `sast`). If it has the job `<PACKAGE_JOB>` or any deploy job: ask him to cancel it at once, and STOP. If it failed and has no jobs: ask him for the message at the top of its page, report it, and STOP.
2. Build > Pipeline editor, branch `igor-dev`: the message above the editor, and the tab "Full configuration". Ask him to paste the message, and from "Full configuration" the blocks `variables:` and `workflow:`, and only the `rules:` of `<PACKAGE_JOB>` and `<FIRST_DEPLOY_JOB>`.

| What it shows                                        | What to do                                                                                                                    |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| The file is valid                                    | Check that `APPNAME`, the `workflow:` rule and the `rules:` of the two jobs are the ones in our file. If not: report it. STOP |
| `Pipeline filtered out by workflow rules` or similar | Expected when the check pretends there was a push. Check the blocks as in the row above                                       |
| `chosen stage does not exist`                        | A shared job uses a stage we do not list. Report the full message. STOP                                                       |
| A project or file of the `include:` was not found    | Igor may not be allowed to read it from this project. Report the full message. STOP                                           |
| Anything else                                        | Report the full message. STOP                                                                                                 |

## Report

Tell Igor:

1. The diff as committed.
2. The two texts of step 4.
3. What step 6 showed, with the pasted blocks.

Then stop.
