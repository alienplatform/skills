# A Helm chart from Dockerfiles or a compose file

Write one only when the repo has neither a Helm chart nor a Terraform root module, and only after
the person agrees to the plan. You and the person own it afterwards, like any other file.

Docs: [Set up with a coding agent](https://aliendev-git-alon-v2-site-alienplatform.vercel.app/docs/get-started/set-up-with-a-coding-agent.md),
[Helm changes](https://aliendev-git-alon-v2-site-alienplatform.vercel.app/docs/get-started/add-alien-to-your-repo.md).

## Shape

- Put it in `./chart`: `Chart.yaml`, `values.yaml`, `templates/`.
- One Deployment per service. A Service only for services that receive traffic.
- Keep the ports, commands, environment and volumes the compose file or the Dockerfiles define.
- Keep secrets out of the chart. Read them from Kubernetes Secrets the install supplies.

## Images

- Each container reads its whole image from `values.yaml`, for example
  `image: {{ .Values.images.web }}`, with `images.web` set in `values.yaml`.
- For several images, match each image key to its Dockerfile folder or named build stage. Ask
  before adding a stage name to a root Dockerfile.
- Keep the tag or digest of an external image such as `postgres:16`.
- Add `imagePullSecrets: {{ .Values.imagePullSecrets | toJson }}` to each Pod spec
  (`spec.template.spec` for a Deployment or StatefulSet).

## Then

- Without `helm` on `PATH`, `alien init` renders the chart with Helm in Docker.
- Commit the chart, then run `alien init --non-interactive` and `alien check --json`.
- `helm lint` and `helm template` work on the result; pass the values the chart requires.
