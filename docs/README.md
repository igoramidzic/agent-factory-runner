# Setting up the runner's pipeline: tasks for an agent

These files are instructions for the coding agent on the company laptop. The agent does one task file per session, in order. What this repository is for is in [../README.md](../README.md).

**Igor:** the messages to paste are in [prompts.md](prompts.md). Bring each report back before starting the next task: if a report shows something these files did not expect, the files are corrected upstream first.

## Rules for the agent

Read these before every task. They are more important than finishing the task.

1. **One task file per session.** Do the steps in the order written. Do not skip a step. Do not start the next task file.
2. **Do not guess.** A value written like `<THIS>` is a placeholder. The table below or the task says where its real value comes from. If you cannot find it there, STOP and ask Igor. Never invent an address, a project path, a job name or a version.
3. **Do not improve things.** Change only what the task tells you to change. If you think something is wrong, say so in your report.
4. **Know which folder you are in.** Run `pwd` before every `git` command. You commit only in the folder the task names.
5. **The code goes to one place only: `<RUNNER_GITLAB_URL>`, on the branch `igor-dev`.** Before every `git push`, run `git remote get-url origin` and check that it prints `<RUNNER_GITLAB_URL>`. Never push to `main`. Never push to the upstream repository.
6. **Company values stay in the company folders.** Registry addresses, project paths, proxies and people's names are never written in the upstream folders, in a commit message, or in a web search.
7. **Secrets are never written in any file.** When something needs a token or a password, STOP and tell Igor.
8. **When a command fails, stop.** Copy the full error into your report. Do not try a different command unless the task says which.
9. **End with the report the task asks for**, then stop.

## Folders and values

All folders are next to each other in the workspace. Each `cd` and each path in these tasks that starts with a folder's name starts from the folder that holds them all: go back there first.

| Name                         | Value                                                                                                                           |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `<RUNNER_UPSTREAM_REPO_URL>` | `https://github.com/igoramidzic/agent-factory-runner.git`                                                                       |
| `<RUNNER_UPSTREAM_FOLDER>`   | `agent-factory-runner-upstream`: a fresh copy of that repository. You read these files from it. **Read only**                   |
| `<RUNNER_FOLDER>`            | `agent-factory-runner`: the clone of the company GitLab project for the runner. Task 02 makes it                                |
| `<RUNNER_GITLAB_URL>`        | The address of that GitLab project. Igor gives it in his message                                                                |
| `<RUNNER_GITLAB_PATH>`       | The same project as GitLab writes it in a pipeline file: the address without the host in front and without `.git` at the end    |
| `<SERVICE_FOLDER>`           | `agent-factory`: the clone of the company GitLab project for the service. **Read only** in these tasks                          |
| `<TEMPLATES_FOLDER>`         | The clone of the shared pipeline project. Igor gives it. **Read only**                                                          |
| `<TWO_PROJECT>`              | The clone of the project that deploys two Cloud Run services from one image. Igor gives it. **Read only**                       |
| `<JOB_PROJECT>`              | The clone of a project whose pipeline deploys a Cloud Run job. Igor gives it. **Read only**                                     |
| `<JOB_NAME>`                 | `codi-boxes-runner`: the Cloud Run job                                                                                          |
| `<RUNNER_APPNAME>`           | `codi-boxes-runner`: the application as registered in ServiceNow                                                                |
| `<SERVICE_VERSION>`          | The version of the service that is running now: `1-0-` and a number, the tag of its image. Igor reads it in GitLab or Cloud Run |

## The tasks

| File                                               | What it does                                                                  | Needs from Igor first                                  |
| -------------------------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------ |
| [01-collect-facts.md](01-collect-facts.md)         | Checks the facts this design rests on. Changes nothing                        | The folders above; a few answers from GitLab's screens |
| [02-bring-into-gitlab.md](02-bring-into-gitlab.md) | Puts these files in the company GitLab project, without starting a pipeline   | The GitLab project, `<RUNNER_GITLAB_URL>`              |
| [03-pipeline.md](03-pipeline.md)                   | Fills in the pipeline file                                                    | Task 01's report, accepted                             |
| [04-first-deploy.md](04-first-deploy.md)           | Deploys the service's image to the job once, by hand, and runs the job        | The job applied by Terraform                           |
| agent-factory, `docs/runners/04-pipeline.md`       | Makes the service's pipeline start this one. It changes the service's project | Task 04 done                                           |
| [05-updating.md](05-updating.md)                   | Later: brings in changes from the upstream repository                         | Nothing new                                            |

Nothing uses the job until agent-factory's `docs/runners/05-turn-it-on.md`. Until then a mistake here cannot stop a task. It could only reach the running service by deploying under the service's name; tasks 03 and 04 check for that.
