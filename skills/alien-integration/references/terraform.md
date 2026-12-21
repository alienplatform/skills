# Terraform

Docs: [Terraform changes](https://aliendev-git-alon-v2-site-alienplatform.vercel.app/docs/get-started/add-alien-to-your-repo.md),
[Terraform helm_release](https://aliendev-git-alon-v2-site-alienplatform.vercel.app/docs/install/kubernetes-terraform.md).

## Folder

- Keep the root module in its own folder, such as `infra/terraform`, with local modules under
  `infra/terraform/modules/`. A release includes every tracked file in that folder.
- If `main.tf` sits at the product root, ask before moving it, check relative paths, and commit
  the move before `alien init`.
- Keep state, plans and variable files outside the template folder.

## Terraform alone

- `alien init` needs at least one `Dockerfile` tracked by Git outside the Terraform folder, in
  a folder named for its image (`functions/ingest/Dockerfile` gives the image ID `ingest`).
  If the module only creates infrastructure, stop and explain. Never add a dummy image.
- `alien init` adds `modules/<name>-operator/` and `operator.tf`. Commit them unchanged.
- It edits an image field only when it is plainly `var.images["<image>"]`. When it cannot edit
  safely it writes nothing and prints the lines to add: add them yourself, then check again.
- Check that each image ID matches the function or service that uses it.

## Terraform with a Helm chart

- `alien init` adds the operator to the chart and records the Terraform folder in
  `alien.yaml`. Check that `templates.helm` points to the chart.
- If Terraform installs the chart with `helm_release`, declare every variable the install fills
  in. The list is in the docs under "Variables the install fills in". Terraform only warns
  about an undeclared value, so a missing `enrollment_code` never reaches the operator.
