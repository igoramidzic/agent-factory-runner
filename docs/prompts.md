# Prompts for the tasks

For Igor: the message to paste into a new agent session, one session per task, in this order. Fill in the one value in square brackets before pasting.

Each prompt is the start below, then the values block.

## The start of every prompt

```text
In the folder that holds the agent-factory folder, run `rm -rf agent-factory-runner-upstream && git clone --depth 1 https://github.com/igoramidzic/agent-factory-runner.git agent-factory-runner-upstream`. Read `agent-factory-runner-upstream/docs/README.md` completely. Then do `agent-factory-runner-upstream/docs/[TASK FILE]` and nothing else. Never edit, commit or push in `agent-factory-runner-upstream`. Follow the task's steps exactly, in order. Stop at the end and give me the report it asks for.
```

`[TASK FILE]` is `01-collect-facts.md`, `02-bring-into-gitlab.md`, `03-pipeline.md`, `04-first-deploy.md` or, later, `05-updating.md`.

## The values block

```text
Values:
- <RUNNER_GITLAB_URL> is [the address of the runner's GitLab project]
- <SERVICE_FOLDER> is agent-factory
- <RUNNER_FOLDER> is agent-factory-runner
- <TEMPLATES_FOLDER> is cicd_templates
- <TWO_PROJECT> is agent-codebase-analyst
- <JOB_PROJECT> is autoreview
- <JOB_NAME> is codi-boxes-runner
- <RUNNER_APPNAME> is codi-boxes-runner
All folders are next to each other, in the folder that holds the agent-factory folder.
```

## Task 01, complete

```text
In the folder that holds the agent-factory folder, run `rm -rf agent-factory-runner-upstream && git clone --depth 1 https://github.com/igoramidzic/agent-factory-runner.git agent-factory-runner-upstream`. Read `agent-factory-runner-upstream/docs/README.md` completely. Then do `agent-factory-runner-upstream/docs/01-collect-facts.md` and nothing else. This task only reads: change no file, commit nothing, push nothing. Follow the task's steps exactly, in order. Stop at the end and give me the report it asks for.

Values:
- <SERVICE_FOLDER> is agent-factory
- <TEMPLATES_FOLDER> is cicd_templates
- <TWO_PROJECT> is agent-codebase-analyst
- <JOB_PROJECT> is autoreview
- <JOB_NAME> is codi-boxes-runner
- <RUNNER_APPNAME> is codi-boxes-runner
All folders are next to each other, in the folder that holds the agent-factory folder.
```

## What to have ready for task 03

Paste the first table of task 01's report and its table of jobs after the values block: the new session has not seen them.

## After task 04

Go to agent-factory: `docs/runners/04-pipeline.md`, with the prompt from its `docs/runners/prompts.md`.
