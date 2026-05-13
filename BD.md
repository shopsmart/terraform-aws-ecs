# Changes made for Brad's Deals

Changes made to the fork:
  - Task definition family appended with `-initial` to protect Terraform's
    placeholder from ECS task definition cleanup scripts. GHA deploys use
    the standard `${name}` family; cleanup scripts skip `*-initial` families.
  - Ignores `container_definitions`, `cpu`, `memory`, `requires_compatibilities`,
    and `tags` on the task definition, since GHA registers new revisions rather
    than Terraform managing the live container configuration.
  - Ignores `task_definition` and `tags["version"]` on `aws_ecs_service.this`
    since GHA manages deploys and version tagging externally.
  - Does NOT use the `ignore_task_definition_changes = true` service variant
    because that variant also ignores `load_balancer`, which is managed by
    Terraform via `aws-ecs-networking` and should not be silently ignored.

## Updating

If cloning through the `gh` cli, it will automatically set up an `upstream` remote.
Otherwise, add it manually:

```bash
git remote add upstream https://github.com/terraform-aws-modules/terraform-aws-ecs.git
```

Sync the `bd` branch with upstream when needed (via the GitHub UI "Sync fork" button or command line).

Pull the latest upstream tag and push to our fork:

```bash
git pull upstream $RELEASE_TAG
git push origin $RELEASE_TAG
```

Checkout the upstream tag, create a BD release branch, merge in BD changes, tag, and push:

```bash
git checkout $RELEASE_TAG
git checkout -b bd-release/$RELEASE_TAG
git pull --no-rebase origin bd
git tag $RELEASE_TAG-bd
git push origin $RELEASE_TAG-bd
```

Optional: cut a GitHub release from the tag:

```bash
gh release create $RELEASE_TAG-bd --title "$RELEASE_TAG-bd" --notes ""
```
