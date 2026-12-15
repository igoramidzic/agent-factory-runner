# agent-factory-runner

Deploys the **runner** of [agent-factory](https://github.com/igoramidzic/agent-factory): the Cloud Run job `codi-boxes-runner`. Each execution of the job runs one task of the factory and exits.

**There is no program in this repository.** The runner is the factory's own image, started with `AF_START_ROLES=runner`. This repository holds only the pipeline that gives the job that image. It exists because the company wants one ServiceNow application per GitLab project, and the runner is an application of its own.

```
 agent-factory pipeline                      agent-factory-runner pipeline
 ──────────────────────                      ─────────────────────────────
 build the image 1-0-57
 deploy it as the service  ── starts, with ──►  package and deploy the SAME image
                              SERVICE_VERSION    as the job codi-boxes-runner
                              = 1-0-57
```

| What                                                       | Where it is                                                                 |
| ---------------------------------------------------------- | --------------------------------------------------------------------------- |
| The runner's code (worker, database schema, `Dockerfile`)  | agent-factory                                                               |
| Which task runs when, and starting the job                 | agent-factory, the dispatcher (`docs/runners.md` there)                     |
| The job itself: size, service account, database, variables | Terraform, in the company's resources repository                            |
| Which image the job runs                                   | **here**: [.gitlab-ci.yml](.gitlab-ci.yml)                                  |
| The step that starts this pipeline                         | agent-factory's company pipeline file (`docs/runners/04-pipeline.md` there) |

## Why no build

The runner and the service share one database and one schema, so they must be the same code. Four ways to get there were weighed:

| Option                                                     | What can drift                                                         | What only the company side can confirm                                                                                      |
| ---------------------------------------------------------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **1. Deploy the service's image as it is (chosen)**        | Nothing inside the image: it is the same one, byte for byte            | A pipeline may start another project's; the shared jobs run without a build and accept an image from another project's path |
| 2. A thin image, `FROM` the service's                      | Little: one layer on top                                               | All of option 1, plus: the build may pull from the other project's path, and can be told which version                      |
| 3. Fetch agent-factory's source at a pinned ref, and build | The base image, packages and agent CLI can differ between two builds   | Job tokens or a deploy key to read the other project; whether the build job can fetch a second repository                   |
| 4. A full copy of the factory's code                       | Everything, whenever one of the two copies is merged and not the other | Nothing new, but every update and every conflict is done twice                                                              |

Option 2 adds only `AF_START_ROLES=runner`, which the job already gets from Terraform, so its extra build buys nothing. It is the fallback if the company's pipeline insists on building. The facts were checked on the company side (see [docs/README.md](docs/README.md#what-task-01-found)): the shared jobs take the image from one variable, need no build, and another project there already deploys an application whose image has a different name.

What option 1 leaves to go wrong is **when**, not what: the service is deployed and the runner is not yet, or its pipeline failed. Three things cover that:

- the service's pipeline waits for this one and fails when it fails;
- a runner newer than the database refuses to take a task, and one older than it says so in its log;
- the factory writes on a task's page when runners start but never take it.

[docs/fallbacks.md](docs/fallbacks.md) says what to do when one of the facts turns out otherwise.

## Deploying by hand, and going back

Normally nothing is done here: a deploy of the service deploys the runner. By hand, in the company GitLab: Build > Pipelines > New pipeline, branch `igor-dev`, `SERVICE_VERSION` set to the service's version (`1-0-<number>`, the tag of its image), and the environment chosen in the same form. Environments after the first one are only deployed this way. To go back, deploy the older service first, then this with the same older version.

## Two copies

This public repository has placeholders (`<LIKE_THIS>`) where the company's values go. The company's GitLab project has a copy with the values filled in, on the branch `igor-dev`. Registry addresses, project paths, tokens and proxies never come back here.

How the copy is made and kept up to date, step by step for the agent on the company laptop, is in [docs/](docs/README.md).
