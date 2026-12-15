# Prompts for the tasks

For Igor: the message to paste into a new agent session, one session per task, in this order. Fill in the values in square brackets before pasting. Task 01 is done; start with task 02.

Each prompt is the start below, then the values block.

## The start of every prompt

```text
In the folder that holds the agent-factory folder, run `rm -rf agent-factory-runner-upstream && git clone --depth 1 https://github.com/igoramidzic/agent-factory-runner.git agent-factory-runner-upstream`. Read `agent-factory-runner-upstream/docs/README.md` completely. Then do `agent-factory-runner-upstream/docs/[TASK FILE]` and nothing else. Never edit, commit or push in `agent-factory-runner-upstream`. Follow the task's steps exactly, in order. Stop at the end and give me the report it asks for.
```

`[TASK FILE]` is `02-bring-into-gitlab.md`, `03-pipeline.md`, `04-first-deploy.md` or, later, `05-updating.md`.

## The values block

```text
Values:
- <RUNNER_GITLAB_URL> is [the address of the runner's GitLab project]
- <SERVICE_FOLDER> is agent-factory
- <RUNNER_FOLDER> is codi-boxes-runner
- <TEMPLATES_FOLDER> is cicd_templates
- <JOB_NAME> is codi-boxes-runner
- <RUNNER_APPNAME> is codi-boxes-runner
All folders are next to each other, in the folder that holds the agent-factory folder.
```

## Tasks 03 and 04: more values

Add these lines to the values block. They are in task 01's report (its steps 1, 2 and 5), and are not written here because this repository is public.

```text
- <TEMPLATES_PROJECT> is [the project in the first entry of the service's include block]
- <PIPELINE_FILE> is [the file there that has the package and deploy jobs]
- <PACKAGE_JOB> is [the package job]
- <FIRST_DEPLOY_JOB> is [the deploy job of the first environment]
- <ENV_VARIABLE> is [the variable that chooses the environment, without $]
- <FIRST_ENV> is [the first environment, as that variable writes it]
- <JOB_IMAGE> is [only task 04: the address the deploy script copies the job's image to, ending in :latest]
```

## After task 04

Go to agent-factory: `docs/runners/04-pipeline.md`, with the prompt from its `docs/runners/prompts.md`.
