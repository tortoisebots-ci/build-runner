# build-runner

Linux and Windows builds for the TortoiseBots projects, whose code lives on GitLab
(gitlab.com/tortoisebots). Nothing here runs on its own: a dev -> main merge request on
GitLab starts the matching workflow for that MR's commit, and each job reports its result
back to the MR as a commit status.

| Workflow | Project |
| --- | --- |
| `tbf.yml` | tortoisebots/TortoiseBotsForever |
| `tb.yml` | tortoisebots/TortoiseBots |

Secrets: `GITLAB_TOKEN_TBF`, `GITLAB_TOKEN_TB` (GitLab project access tokens, Developer, `api`).
