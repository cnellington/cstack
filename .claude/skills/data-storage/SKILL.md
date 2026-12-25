---
name: data-storage
description: Remote storage for large files, datasets, documents, presentations, reports, and other non-code projects, using GCS by default. Use when choosing a storage location or setting up data access and sync.
user-invocable: true
disable-model-invocation: false
---

# Data storage and curation

Use remote storage for large files and non-code projects such as documents,
presentations, and reports. This skill uses GCS by default, but remote storage
can use Box, Dropbox, Google Drive, iCloud storage, or another service.

Follow the user's or project's chosen service. Record the remote location,
access requirements, and sync or recovery procedure in the project skill or docs.
For another service, use its supported tools and storage layout. The bucket rules,
local mirror layout, and commands below describe the default GCS workflow.

## Default GCS storage rules

GCS holds retained research artifacts. Local mirrors are working copies.

Record the bucket and resource prefix for retained datasets, checkpoints,
embeddings, and run artifacts in the owning repository and experiment README.
Confirm bucket ownership before using an existing bucket. Selecting a project
in gcloud does not change which project owns a bucket. Manage new buckets and
their permissions through the project's infrastructure configuration. Do not
use a Terraform state bucket for application or research data.

- Git holds source, configuration, manifests, small test fixtures, and compact
  figures or tables needed to review a document. Keep bulk datasets, checkpoints,
  and generated run artifacts in GCS, outside source checkouts.
- Retained large artifacts belong in the bucket. Being regenerable does not by
  itself justify archival: experiment products are the protocol and top-level
  results, with enough documentation to rerun them. Keep intermediates only for
  a concrete evidence or rerun-cost reason.
- The repo must be reproducible. Required inputs must be committed, pullable, or
  regenerable through documented commands. Preserve code/data revisions and
  configuration; do not require a full experiment database or every candidate
  artifact merely to close out a session.
- Do not back up environments, caches, duplicate source bundles, or live databases
  as research artifacts. Database backups follow the service's recovery procedure.

## One local mirror per machine

Export exactly one WORKSPACE_DATA_DIR for the machine. The workspace
[.env.example](../../../.env.example) defaults to `${HOME}/.workspace-data`.
Follow the [local mirror setup](../../../README.md#local-data-mirror).
All projects and worktrees reuse it. Its immediate children are GCS bucket
names. Never create a separate mirror root for a task or run. If the machine
root is unknown, establish it before preparing data rather than inventing a
project-local directory. Do not load .env implicitly.

```text
$WORKSPACE_DATA_DIR/
  <bucket-name>/
    <project>/<resource>/
```

Experiment code stays in its owning repository. Use the project skill for
experiment layout and the matching output prefix. Workspace scratch holds
session notes, not the durable data mirror.

## GCS access and sync

Install the [Google Cloud CLI](https://docs.cloud.google.com/sdk/docs/install).
Use your own account and an existing bucket you are authorized to access. Replace
the example values below with the project ID and bucket recorded by the project.

```sh
gcloud auth login
export GCP_PROJECT_ID='your-gcp-project'
export DATA_BUCKET='your-data-bucket'
gcloud storage buckets describe "gs://$DATA_BUCKET" --project="$GCP_PROJECT_ID"
```

Check the reported owning project and bucket settings. Keep research buckets
private and enable versioning through the project's infrastructure configuration
before publishing retained artifacts. CLI login and application-default login are
separate: use the project's documented application-default credentials or workload
identity setup when running client-library code. See
[Cloud Storage authentication](https://docs.cloud.google.com/storage/docs/authentication).

Follow the project's documented CLI and environment contract first. Versioned
assets can require a release publisher that verifies manifests and refuses
overwrites; generic rsync must not bypass that boundary.

For ordinary directory transfers with no managed publication protocol, set a
resource prefix and preview a download:

```sh
: "${WORKSPACE_DATA_DIR:?Source the workspace .env first}"
: "${DATA_BUCKET:?Set DATA_BUCKET first}"
export DATA_PREFIX='your-project/your-resource'
mkdir -p "$WORKSPACE_DATA_DIR/$DATA_BUCKET/$DATA_PREFIX"
gcloud storage rsync "gs://$DATA_BUCKET/$DATA_PREFIX" "$WORKSPACE_DATA_DIR/$DATA_BUCKET/$DATA_PREFIX" --recursive --dry-run
```

Inspect the proposed changes, then repeat without --dry-run to download. To
preview publishing changes back to the same prefix:

```sh
: "${WORKSPACE_DATA_DIR:?Source the workspace .env first}"
: "${DATA_BUCKET:?Set DATA_BUCKET first}"
: "${DATA_PREFIX:?Set DATA_PREFIX first}"
gcloud storage rsync "$WORKSPACE_DATA_DIR/$DATA_BUCKET/$DATA_PREFIX" "gs://$DATA_BUCKET/$DATA_PREFIX" --recursive --dry-run
```

Check the destination and changed files before repeating without --dry-run.
Rsync is directional and can overwrite changed destination objects; resolve
conflicting edits before transfer. Do not add deletion flags or sync the entire
machine data root. See the
[rsync reference](https://docs.cloud.google.com/sdk/gcloud/reference/storage/rsync).

After transfer, inspect a new dry run and verify the project's expected files and
hashes. Record the data prefix, relevant object generations or manifest hashes,
and code revision in the experiment README or session evidence. A successful
command alone is not evidence that the right data was published.
