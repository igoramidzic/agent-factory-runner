# Task 01: collect facts

> **Done once, on 2026-12-14.** The findings are in [README.md](README.md). Do it again only if Igor asks for it.

Read [README.md](README.md) first. Its rules apply to this task.

## Goal

A report. You change **no file** in this task, in any folder. Do not commit. Do not push.

The runner's pipeline will do only this: take the image that the service's pipeline already built, and deploy it as the application `<RUNNER_APPNAME>`. Nobody has tried that here yet. This task finds out whether the shared pipeline files allow it.

For every answer, give the **file name and the lines that prove it**. If the files do not answer a question, write "not found". Do not fill a gap with what is usual in GitLab.

If Igor's message did not give you `<TEMPLATES_FOLDER>`, `<TWO_PROJECT>` and `<JOB_PROJECT>`: STOP and ask.

## Steps

### 1. The service's pipeline file

```sh
cd <SERVICE_FOLDER>
pwd
git status --short --branch
git fetch origin igor-dev
git show origin/igor-dev:.gitlab-ci.yml
```

Expected: a file with an `include:` block and a `variables:` block that has at least `TLA`, `APPNAME`, `appVersion`, `REGISTRY` and `CS_IMAGE`. If one of those five is missing: write that at the top of your report and go on.

Copy the whole file into your report. Then answer:

1. What is the exact line for `appVersion`? Is it `1-0-${CI_PIPELINE_IID}`?
2. What is the exact line for `CS_IMAGE`? Replace the variables in it by their values from the same file. Does the result have the form `${REGISTRY}/${TLA}/agent-factory:1-0-<number>`?
3. Are there jobs in this file whose names end in `_runner`? List their names. (They are left over from an earlier try.)

### 2. Every job the shared files bring

The `include:` block names one or more files, from one or more projects. Read each of them completely, and every file they include themselves.

```sh
cd <TEMPLATES_FOLDER>
pwd
git pull --ff-only
```

- If an included file is in a project that is not cloned on this laptop: list that project and file under "could not read", and go on.
- If `git pull` fails: write the error down and go on with the files as they are.

Make one table with **every job** these files define (leave out hidden jobs, whose names start with a dot, but follow them when a job uses `extends:`):

| Job | Stage | `rules:` / `only:` / `except:` (copied) | `needs:` and `dependencies:` (copied) | Automatic or manual |
| --- | ----- | --------------------------------------- | ------------------------------------- | ------------------- |

Mark in the table which job builds the image, which one makes the package, and which ones deploy, with the environment of each. From here on, they are **the build job**, **the package job** and **the deploy jobs**.

Is the build job's name exactly `kaniko`? Answer yes or no, with its name.

### 3. Can a pipeline run without the build job?

1. Does the package job, or any deploy job, name the build job in `needs:` or `dependencies:`? Is that need marked `optional: true`?
2. Does the package job, or any deploy job, read a file or a variable that the build job produced (an artifact, a `dotenv` report, an image digest)? Quote the lines.
3. Which jobs in the table check or scan the source code or the image (tests, quality, security)? For each: would it run in a project that has only a README, a pipeline file and a `docs` folder? Does a deploy job need it?

### 4. Which image is deployed?

1. From which variable do the package job and the deploy jobs take the image? Quote every line where the image's address is used or put together.
2. Is any part of that address made from `APPNAME`, `IMAGE_NAME`, `IMAGE`, `DOCKERTAG`, `appVersion`, `CI_PROJECT_NAME` or `CI_PROJECT_PATH`? Quote the lines. For each of these names, say where the shared files use it at all.
3. Does any line check that the image belongs to the application or to the project (for example by comparing a path or a name)? Quote it.
4. Is the image copied to another registry for a later environment? By which job, and from which variables?

In `<TWO_PROJECT>`, read `.gitlab-ci.yml` and every file under `.gitlab/ci/`:

```sh
cat <TWO_PROJECT>/.gitlab-ci.yml
ls <TWO_PROJECT>/.gitlab/ci
```

5. Quote the package and deploy jobs of its second application, with their `APPNAME` and `CS_IMAGE`. Is the image's path different from the application's name there?

In `<JOB_PROJECT>`, read the same files:

6. Which variables does it set for the Cloud Run **job** that the service's file does not set?

### 5. What has to be true about how the pipeline was started?

The runner's pipeline is started by another pipeline or by hand, not by a push.

```sh
cd <TEMPLATES_FOLDER>
grep -rn "CI_PIPELINE_SOURCE\|CI_COMMIT_BRANCH\|CI_COMMIT_REF_NAME\|CI_DEFAULT_BRANCH\|RELEASE_BRANCH\|CI_MERGE_REQUEST" . | grep -v "^./.git/"
grep -rn -A 12 "^workflow:" . | grep -v "^./.git/"
grep -rn "trigger:" . | grep -v "^./.git/"
```

Copy the three outputs. Then answer:

1. `CI_PIPELINE_SOURCE` is `pipeline` when another project's pipeline starts this one, and `web` when a person starts it by hand. With each of those two values, on the branch `igor-dev`, with the service's `RELEASE_BRANCH`: do the package job and the deploy jobs run? Go through their rules one at a time.
2. Does a shared file have a `workflow:` block? Does it set variables in it? (Our file has its own `workflow:`, which replaces that one.)
3. Is there an example of a pipeline that starts another project's pipeline (`trigger:` with `project:`)? Quote it.

### 6. How are the application and the project tied together?

In the package job and the deploy jobs, follow what happens with `APPNAME`.

1. Quote the lines that look `APPNAME` up.
2. Is the GitLab project (`CI_PROJECT_ID`, `CI_PROJECT_PATH`, `CI_PROJECT_NAME`) sent along or compared with the registration? Quote the lines.

### 7. For the fallback only

If the design above does not work, the runner's project will build a very small image that starts `FROM` the service's image. In the build job:

1. Can a value be passed to the `Dockerfile` (a variable that ends up in `--build-arg`)? Quote the line.
2. With which credentials does it sign in to the registry? Give the **names** of the variables, never their values. Do they allow reading another project's path under the same `TLA`? Write "not found" if the files do not say.

### 8. Questions for Igor

Ask Igor these, all at once, and copy his answers:

1. Does the GitLab project for the runner exist? What is its address, and which files are in it now? Is it the project named in the ServiceNow registration of `<RUNNER_APPNAME>`?
2. In that project, what is your role (Project > Manage > Members)?
3. In that project, under Settings > CI/CD > Variables: what is "Minimum role to use pipeline variables" set to?
4. On GitLab's help page (`/help`): which version is it?
5. In the cloud console: does the job `<JOB_NAME>` exist? Which image does it show?
6. Who usually starts the service's pipeline: you, or other people as well? (Whoever starts it must also be allowed to start the runner's.)

If he cannot answer one, write "not known".

## Report

Start with this table. Write `yes`, `no` or `not found` in the second column, and the step that proves it in the third.

| The design needs this                                                                | Answer | Step |
| ------------------------------------------------------------------------------------ | ------ | ---- |
| A. The build job can be left out, and the package and deploy jobs still run          |        | 3    |
| B. The deployed image comes from `CS_IMAGE` alone                                    |        | 4    |
| C. An image whose path does not contain the application's name is accepted           |        | 4    |
| D. The package and deploy jobs run when the pipeline was started by another pipeline |        | 5    |
| E. The package and deploy jobs run when the pipeline was started by hand             |        | 5    |
| F. The runner's GitLab project is the one registered for `<RUNNER_APPNAME>`          |        | 6, 8 |
| G. Igor's role is at least the "Minimum role to use pipeline variables"              |        | 8    |
| H. No check or scan job blocks the deploy of a project without source code           |        | 3    |

Below it, under one heading per step, all the outputs, answers and quoted lines of steps 1 to 8, and the list "could not read".

Then stop. Do not propose changes.
