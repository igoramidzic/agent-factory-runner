# If a fact turns out otherwise

For Igor, and for whoever corrects these files: not a task for the agent. The letters are the rows of the table in [task 01](01-collect-facts.md)'s report. None of this has been tried. Take the first fallback that fits, change the task files upstream, and go on.

## D or G is no: the service's pipeline cannot start this one

GitLab passes the version as a pipeline variable. Whoever starts the service's pipeline needs a role in **this** project that is at least "Minimum role to use pipeline variables" (Settings > CI/CD > Variables; on a company's own GitLab the default is Maintainer). Try first to get the role, or the setting lowered to Developer.

Otherwise the design stays and the trigger goes: skip agent-factory's `docs/runners/04-pipeline.md`, and start this pipeline by hand after every deploy of the service, as task 04 does. What is lost is that nobody can forget it. A forgotten one shows in the runner's log as an image older than the database, but only if the database changed too.

## E is no: the shared jobs run only for a push

Then the version is a line in the file instead of a question. In `.gitlab-ci.yml`, `SERVICE_VERSION` becomes a plain value (`SERVICE_VERSION: "1-0-57"`), changed and pushed by hand after each deploy of the service. The `workflow:` rule stays as it is. The service's pipeline could make that commit itself, but only with a token that may write to this project: a secret to look after, so only if the by-hand way proves too much.

## A is no: something needs the build job

- It is only named in `needs:`: give the package job a `needs: []` of its own here. A list in our file replaces the shared one.
- It produces something the package job reads (a digest, a file): either a small job of our own produces the same from `CS_IMAGE`, or the thin image below.

## B, C or H is no: the image must be this project's own

Then a thin image, built here on top of the service's. This is its whole `Dockerfile`:

```dockerfile
# The service's own image; only the role differs.
ARG SERVICE_IMAGE
FROM ${SERVICE_IMAGE}
ENV AF_START_ROLES=runner \
    AF_DB_EMBEDDED=false
```

In `.gitlab-ci.yml`: the `kaniko:` block that turns the build off goes away, `DOCKERFILE` and the other build variables come in from the service's file, and `CS_IMAGE` becomes `${REGISTRY}/${TLA}/codi-boxes-runner:${appVersion}`. `SERVICE_VERSION` and the rule stay.

It needs two more facts, both asked in task 01, step 7:

- the build must be able to pull the service's image from the other project's path;
- `SERVICE_IMAGE` must reach the build (`--build-arg SERVICE_IMAGE=${REGISTRY}/${TLA}/agent-factory:${SERVICE_VERSION}`). If the shared job cannot pass it, the version is written in the `FROM` line and changed by hand.

The images are then no longer the same code in the console, so task 04's step 4 has to compare the base image in the build log instead.

## F is no: the registration names another project

Nothing here can fix that. The registration in ServiceNow has to name this GitLab project.

## Not fallbacks

Building from agent-factory's source at a pinned ref, or keeping a full copy of the code here: both make a second build of the same code, which can differ from the first one. Only if the thin image is impossible as well.
