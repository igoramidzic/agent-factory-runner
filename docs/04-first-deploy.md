# Task 04: the first deploy, by hand

Read [README.md](README.md) first. Its rules apply to this task.

## Goal

Igor starts the runner's pipeline once, by hand. The job `<JOB_NAME>` then has the same image as the service, and one run of it ends as expected. You change no file. You tell Igor what to do, and read what he pastes.

## Before you start, Igor must confirm all of these

1. Task 03 is done and its report accepted.
2. The job `<JOB_NAME>` exists in the cloud console, made by Terraform.
3. The service's newest **deploy** to the first environment went well, and no pipeline of the service is running now. (A push to the service only builds an image. The deploy is a pipeline someone started by hand.)

If one is no: STOP.

## Steps

### 1. Which version does the service run?

Ask Igor to open the service in the cloud console and to read you its image.

- It ends in `:1-0-` and a number: that part after the `:` is `<SERVICE_VERSION>`.
- It ends in `@sha256:` and a long code: ask him for the number of the service's newest pipeline that **deployed** successfully, not of a newer one that only built. In GitLab a pipeline has two numbers; the **IID** is the small one. The job that built the image shows the tag it pushed at the end of its log: take the tag from there.

Write the version down. It must look like `1-0-57`. Do not go on with a version you are not sure of.

Ask him for the job's current image too. Write it down: that is how you will see that it changed.

### 2. Igor starts the pipeline

Tell Igor, with the real version filled in:

1. In GitLab, in the project `codi-boxes-runner`: Build > Pipelines > New pipeline.
2. Branch: `igor-dev`.
3. The variable `SERVICE_VERSION` is already in the form. Put `<SERVICE_VERSION>` in its value field. The variable `<ENV_VARIABLE>` is there too: leave it at `<FIRST_ENV>`.
4. Start it. Then, **before any deploy job runs**, open the package job's log and paste it.

The deploy job of the first environment starts by itself after the package job, so the log may only be read afterwards. That is fine: the pipeline's own rule lets it run only as `<RUNNER_APPNAME>`.

| What happens                                         | What it means, and what to do                                                                                                                              |
| ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The pipeline starts                                  | Go to step 3                                                                                                                                               |
| `Pipeline filtered out by workflow rules`            | The value is empty or has another form than `1-0-<number>`. Ask him to check it and to try **once** more. The same again: STOP and report                  |
| `Insufficient permissions to set pipeline variables` | Igor's role in this project is below "Minimum role to use pipeline variables" (Settings > CI/CD > Variables). Igor has to get one of the two changed. STOP |
| `job needs ... but ... does not exist`               | A shared job needs one we left out. Report the full message. STOP                                                                                          |

### 3. Read the logs

Ask Igor for the list of the pipeline's jobs, and the logs of the package job and of the deploy job of the **first** environment. Ask him not to start deploy jobs of other environments.

Check in the logs: the application is `<RUNNER_APPNAME>`, and the image ends in `agent-factory:<SERVICE_VERSION>`.

| The log shows                                                           | What to do                                                                                                                                            |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Both jobs are green, with that application and that image               | Go to step 4                                                                                                                                          |
| The application is **`agent-factory`**, or the service's own name       | Ask Igor to cancel the pipeline at once and to check that the web app still works. STOP                                                               |
| The application or its platform was not found                           | The registration of `<RUNNER_APPNAME>` is missing or not finished. Report the line. STOP                                                              |
| The package job failed at `git tag` or `git push --tags`                | The job may not write a tag to this project, or the tag is already there because the job was started twice. Report the lines, without any token. STOP |
| The image in the log ends in `.zip`                                     | `DOCKERFILE` did not arrive. Ask Igor to cancel the pipeline. Report our file's `variables:`. STOP                                                    |
| The registration belongs to another project                             | Report the line. STOP                                                                                                                                 |
| The image was not found, or may not be read                             | Report the line with the image's address, and say which job failed. STOP                                                                              |
| A scan or a check failed because there is no source code or no build    | Report the job and the line. STOP                                                                                                                     |
| `PERMISSION_DENIED` on `run.jobs.update` or `iam.serviceaccounts.actAs` | The pipeline's own identity may not deploy this job. Report the full error: it is fixed in Terraform, not here. STOP                                  |
| `NOT_FOUND` for the job                                                 | The Cloud Run name in the registration differs from `<JOB_NAME>`. Report the command from the log. STOP                                               |
| It deployed a Cloud Run **service** named like the runner               | The registration says service, not job. Report the log, and tell Igor that a stray service may need deleting. STOP                                    |
| Anything else                                                           | Report the full error. STOP                                                                                                                           |

### 4. Point the job at its image, once

The company's deploy script treats a job differently from a service. It copies the image to `<JOB_IMAGE>`, always under the tag `latest`, and **does not touch the job**. So after a green deploy the job still has Terraform's stand-in image, until someone points it at `<JOB_IMAGE>`. That is done once per environment, by hand: Terraform ignores the job's image.

Ask Igor which image the job has now.

- It is `<JOB_IMAGE>`: nothing to do.
- It is another one: ask him to open the job `<JOB_NAME>` in the cloud console, choose to edit its configuration, replace **only** the container image URL by `<JOB_IMAGE>`, and save. If he may not edit the job: STOP and report the message.

Then ask him to compare two codes (`sha256:...`) in the registry: the one of `<JOB_IMAGE>`, and the one of the service's image. They must be the same. If not: report both. STOP.

Also ask him to check that the job still has 2 CPUs, 4 GiB, 0 retries, a task timeout of 4 hours, the service's service account, the Cloud SQL connection, and the variable `AF_START_ROLES` = `runner`. Neither the deploy nor the edit may have changed any of these. If one is different: report which. STOP.

### 5. Run the job once

Ask Igor to press "Execute" on the job in the cloud console, and to paste the execution's whole log.

| The log shows                                                                         | What it means                                                                                                                                                       |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `worker started` with `"mode":"once"`, then `queue empty`, and the execution succeeds | Correct: the right image, the right role, and it reaches the factory's database                                                                                     |
| `the database lacks migrations this runner needs`                                     | It reached the database, but the service has not set it up. **Expected while the service still uses the database inside its own container.** Not a fault; report it |
| `relation ... does not exist`                                                         | The same, from an image older than that message. Report it                                                                                                          |
| `this runner's image is older than the database`                                      | The job has an older image than the service. Compare step 4 again. STOP                                                                                             |
| It ends at once and the log has none of the factory's lines                           | The job still has the stand-in image. Do step 4. If that was done: STOP and report the image shown on the execution                                                 |
| It starts the API, or `AF_DB_EMBEDDED: PostgreSQL ... is running`                     | `AF_START_ROLES` did not arrive. Report the job's variables by name. STOP                                                                                           |
| `Unknown program "runner"`                                                            | The service's image is older than the runner. agent-factory's `docs/runners/02-bring-in-the-code.md` has to be done first. STOP                                     |
| `task claimed`                                                                        | The service has work waiting and the runner took a task. Not a fault. Report it, and ask Igor to look at that task                                                  |
| A connection or sign-in error for the database                                        | Report the whole log and the job's `AF_DB_` variables. STOP                                                                                                         |

## Report

Tell Igor:

1. `<SERVICE_VERSION>`, and the job's image before and after.
2. The list of the pipeline's jobs with their results, and the last 20 lines of the package and the deploy job.
3. The row of the table in step 5 that matched, with the log.
4. Whether the deploy jobs of later environments are automatic or wait for a person.

Then stop. The next step is in the service's project: agent-factory's `docs/runners/04-pipeline.md`.
