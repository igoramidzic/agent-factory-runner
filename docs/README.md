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
| `<RUNNER_FOLDER>`            | `codi-boxes-runner`: the clone of the company GitLab project for the runner. It exists already                                  |
| `<RUNNER_GITLAB_URL>`        | The address of that GitLab project. Igor gives it in his message                                                                |
| `<RUNNER_GITLAB_PATH>`       | The same project as GitLab writes it in a pipeline file: the address without the host in front and without `.git` at the end    |
| `<SERVICE_FOLDER>`           | `agent-factory`: the clone of the company GitLab project for the service. **Read only** in these tasks                          |
| `<TEMPLATES_FOLDER>`         | The clone of the shared pipeline project. Igor gives it. **Read only**                                                          |
| `<TWO_PROJECT>`              | The clone of the project that deploys two Cloud Run services from one image. Igor gives it. **Read only**                       |
| `<JOB_PROJECT>`              | The clone of a project whose pipeline deploys a Cloud Run job. Igor gives it. **Read only**                                     |
| `<JOB_NAME>`                 | `codi-boxes-runner`: the Cloud Run job                                                                                          |
| `<JOB_IMAGE>`                | The address the company's deploy script copies the runner's image to, ending in `:latest`. Igor gives it                        |
| `<RUNNER_APPNAME>`           | `codi-boxes-runner`: the application as registered in ServiceNow                                                                |
| `<TEMPLATES_PROJECT>`        | The shared pipeline project, as the service's `include:` writes it. Igor gives it                                               |
| `<PIPELINE_FILE>`            | The file in that project with the package and deploy jobs. Igor gives it                                                        |
| `<PACKAGE_JOB>`              | The shared job that makes the package. Igor gives it                                                                            |
| `<FIRST_DEPLOY_JOB>`         | The shared job that deploys to the first environment. Igor gives it                                                             |
| `<ENV_VARIABLE>`             | The name of the variable that chooses the environment, without `$`. Igor gives it                                               |
| `<FIRST_ENV>`                | The first environment, as that variable writes it. Igor gives it                                                                |
| `<SERVICE_VERSION>`          | The version of the service that is running now: `1-0-` and a number, the tag of its image. Igor reads it in GitLab or Cloud Run |

## What task 01 found

Task 01 has been done once (2026-12-14). It does not have to be done again. Tasks 02 to 04 are written from its report:

- **The build can be left out.** No package or deploy job needs the build job or reads anything from it. So our file does not include the shared file it is in.
- **The image comes from `CS_IMAGE` alone**, and nothing in the shared files compares it with the application's name. The project with two applications deploys an image whose name is not the application's. Two scripts outside the shared files could not be read; the first deploy shows whether they agree.
- **`DOCKERFILE` must not be empty.** Otherwise the package job zips the repository and deploys that instead of `CS_IMAGE`.
- **A pipeline started by another pipeline would run none of the shared jobs**: their rules name only "by hand" and "API". Our file replaces the rules of two jobs, the way the project with two applications does. Later environments keep the shared rules.
- **Deploys start by hand.** By the shared rules, a push to the service's `igor-dev` builds an image and deploys nothing. (One more file the service includes could not be read; its name says it starts deploys to a later environment by itself.) The deploy happens in a pipeline someone starts, with the environment chosen in the form.
- **The package job puts a git tag on the project** (`appVersion`). Ours come from our own pipeline's number, so they do not collide with the service's.
- **Found in task 03:** the company's scans (the job `sast`) are added to this project's pipelines, also after a plain push, and need the stage `test`. Our file has to list it. Such a pipeline deploys nothing.
- **Found in task 04:** a deploy of a **job** only copies the image to `<JOB_IMAGE>`, under the tag `latest`. It does not update the job, and is green all the same. The job has to be pointed at that address once (task 04, step 4).
- **Not settled:** whether the next run of the job takes a newer image from that address by itself. The company's script only makes sense if it does, but Google's documentation does not say it for jobs. agent-factory's `docs/runners/04-pipeline.md`, step 6, checks it.
- **Not settled:** whether the service's pipeline may start this one with variables. Started by hand, it worked.

## The tasks

| File                                               | What it does                                                                  | Needs from Igor first                                  |
| -------------------------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------ |
| [01-collect-facts.md](01-collect-facts.md) (done)  | Checks the facts this design rests on. Changes nothing                        | The folders above; a few answers from GitLab's screens |
| [02-bring-into-gitlab.md](02-bring-into-gitlab.md) | Puts these files in the company GitLab project, without starting a pipeline   | The GitLab project, `<RUNNER_GITLAB_URL>`              |
| [03-pipeline.md](03-pipeline.md)                   | Fills in the pipeline file                                                    | The values above, in his message                       |
| [04-first-deploy.md](04-first-deploy.md)           | Deploys the service's image to the job once, by hand, and runs the job        | The job applied by Terraform                           |
| agent-factory, `docs/runners/04-pipeline.md`       | Makes the service's pipeline start this one. It changes the service's project | Task 04 done                                           |
| [05-updating.md](05-updating.md)                   | Later: brings in changes from the upstream repository                         | Nothing new                                            |

Nothing uses the job until agent-factory's `docs/runners/05-turn-it-on.md`. Until then a mistake here cannot stop a task. It could only reach the running service by deploying under the service's name; tasks 03 and 04 check for that.
