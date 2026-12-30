# Softroad Infrastructure

Specifications and infrastructure as code for the shared Softroad application platform. The first planned workload is [Workshop Inventory](https://github.com/zuercheram/workshop-inventory), with separate development and production environments. Application code stays in its own repository.

## Status

GitHub Spec Kit **1.2.6** is initialized with the Hermes integration and Bash scripts. The [constitution](.specify/memory/constitution.md) defines the owner-only adoption evidence and authorization rules. The [shared platform specification](specs/001-shared-platform/spec.md) is the first feature draft. No infrastructure is provisioned by this repository.

## Working method

1. Start with `/speckit-constitution` and review the platform principles in a pull request.
2. For each change, use `/speckit-specify`, `/speckit-plan` and `/speckit-tasks`. Review each stage before implementing.
3. Use `/speckit-implement` and `/speckit-converge` to implement and verify reviewed work. Keep evidence, operational impact and recovery steps with the change.

A repository merge does not authorize live VPS administration or reinstallation. Keep credentials, private keys, local inventories, unredacted logs and backup data out of Git.

## Local verification

With Git, Bash, Hermes and `specify-cli==1.2.6` installed, run from the repository root:

```sh
specify --version
specify integration status
specify workflow list
bash .specify/scripts/bash/resolve-template.sh spec-template
```

The [project scaffold](.specify/) is versioned. Hermes slash commands are installed in the agent's skills directory, not in Git. See the [Hermes integration guide](https://github.com/github/spec-kit/blob/v1.2.6/docs/integrations/hermes.md) before changing shared skills.
