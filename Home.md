Leeroy is a terminal UI for Jenkins: jobs, build history, pipelines and their
runs, console output, re-running and promoting builds, without leaving the
terminal.

- [Installing](Installing): release archives, building from source
- [Configuration](Configuration): the config file, env vars, TLS, colours
- [Connecting](Connecting): authentication (basic, Keycloak / OpenID
  Connect, headers), proxies
- [Using Leeroy](Using-Leeroy): tabs and global keys
- [Jobs and Builds](Jobs-and-Builds): job list, build details, console
  output, build history
- [Pipelines](Pipelines): pipelines, their runs, promotions, re-running
- [Troubleshooting](Troubleshooting): logs, debug output, common problems
- [Development](Development): architecture, CI, releasing, these docs

The jobs of an instance, with their last result and running builds:

![Jobs tab: every job with its last result](screenshots/jobs.png)

The build history of all jobs, newest first:

![Builds tab: recent builds across all jobs](screenshots/builds.png)

A build's details, here a running one with its progress:

![Build details of a running build](screenshots/build.png)

Pipelines (jobs that trigger other jobs) with the status of their latest run:

![Pipelines tab: each pipeline with its latest run's status](screenshots/pipelines.png)

A run: the builds it triggered, as a tree or (with `v`, shown here) as boxes:

![Run view: a pipeline's latest run as boxes](screenshots/run.png)
