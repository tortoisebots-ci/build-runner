# build-runner

Linux and Windows builds for the TortoiseBots projects, whose code lives on GitLab
(gitlab.com/tortoisebots). Nothing here runs on its own: a dev -> main merge request on
GitLab starts the matching workflow for that MR's commit, and each job reports its result
back to GitLab as a short pipeline on the MR branch (green only when every build passed).

| Workflow | Project |
| --- | --- |
| `tbf.yml` | tortoisebots/TortoiseBotsForever |
| `tb.yml` | tortoisebots/TortoiseBots |

Secrets: `GITLAB_TRIGGER_TBF`, `GITLAB_TRIGGER_TB` (GitLab pipeline trigger tokens: they can only start a pipeline).
