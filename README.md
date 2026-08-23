# GSoC 2026 Final Report — Rupam

project : https://summerofcode.withgoogle.com/programs/2026/projects/iGyBNWXX

mentors : **Radostin Stoyanov**, **Adrian Reber**, **Prajwal Nadig**

proposal: https://docs.google.com/document/d/1MVgEdcJo199HZV5a6rC9gdAIepxJ_NAQpgrVKXDN4rg/edit?usp=sharing



## Overview

This project extends the [checkpoint-restore-operator](https://github.com/checkpoint-restore/checkpoint-restore-operator) to make it a complete checkpoint lifecycle manager. Administrators now declare both *when* checkpoints are created and *how long* they are kept as Kubernetes resources, with no custom scripting required.

The work introduces a `CheckpointSchedule` CRD with four independent trigger types (time, resource, event, annotation), checkpoint pinning to protect archives from garbage collection, a `WorkloadCheckpoint` CRD for whole-workload checkpointing with optional coordinated freeze, CSI volume snapshots for checkpoint/restore consistency, external S3-compatible storage groundwork via a `CheckpointArchive` CRD and a `checkpoint-syncer` DaemonSet, and a `PodRestore` CRD for the restore side. Five pull requests have been merged; three are open and under review.

## Architecture

![architecture](architecture.svg)

## Work Completed

### 1. CheckpointSchedule: automated policy-based checkpointing

*[PR #101](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/101) 

This was the core deliverable of the proposal: the CRD, the controller and the four
trigger subsystems that turn a declarative policy into actual checkpoints.

The `CheckpointSchedule` API type defines the target and the triggers. The target
is a `namespace`, a label `selector` and an optional `containerNames` filter; the
triggers are four independent, individually optional fields. Status carries
`conditions`, `lastCheckpointTime` and `checkpointsCreated` so that a user can see
what the schedule has actually done.

Two shared helpers sit underneath every trigger:

- a **pod selector** that resolves a schedule's target into a concrete list of
  pods and containers, skipping anything that is not running;
- a **checkpoint creator** that performs the checkpoint itself by calling the
  kubelet's `checkpoint` endpoint through the Kubernetes API server proxy. Keeping
  this in one place means the operator never talks to nodes directly, and every
  trigger inherits the same error handling and authentication path.

The four triggers were then added on top of those helpers:

- **time-based** — a periodic runner that fires on the schedule's `interval`;
- **resource-based** — polls container CPU and memory usage and fires when it
  crosses a configured upper or lower bound;
- **event-based** — watches Kubernetes events and fires on the ones the schedule
  names, such as node drain, pod eviction and preemption;
- **annotation-based** — lets an application signal from inside the cluster by
  annotating its own pod, which covers the cases where only the application knows
  it has reached a safe point to checkpoint.


### 2. checkpoint pinning: protecting archives from garbage collection

*[PR #108](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/108)

Once checkpointing is policy-driven, deletion is too — and that creates a risk: a
checkpoint taken at the moment a bug reproduced, or held for a migration, can be
rotated away by the next GC cycle.

The fix is a simple `.keep` sidecar file convention. Drop one next to an archive to
pin it; remove it to unpin. No new API surface, no operator involvement — anything
with access to the checkpoint directory can do it.

Pinned archives are skipped by every deletion path (count rotation, size rotation,
per-file size limit, orphan cleanup). They still count toward retention limits, and
if all remaining candidates are pinned the operator logs a warning instead of
silently doing nothing. Pin state is re-read on every GC cycle with no cache, so
changes take effect on the next pass.

### 3. PodRestore: dependency and CI work on the restore path

*[PR #115](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/115)

This pull request completed the restore side of the lifecycle: a `PodRestore` CRD
and controller, and a node-side `cri-proxy` that performs the actual restore through
the container runtime. The `cri-proxy` design — intercepting restore requests on the
node rather than going through the operator — keeps the restore path clean and
decoupled, which proved to be the right call.

Shipping this PR required a **dependency bump** — `k8s.io/*` to v0.36.2 and
controller-runtime to v0.24.1. A cross-major-version bump on controller-runtime is
not mechanical: it touched the manager setup and the generated deepcopy artifacts,
and had to be validated against the full existing controller set.

Working on this also surfaced an important cluster prerequisite: the kubelet
checkpoint API returns `403` unless `kube-apiserver-kubelet-client` is authorised to
create `nodes/checkpoint`. Every checkpoint path in this project depends on it.

### 4. CheckpointArchive and external storage groundwork

*[PR #132](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/132)

Archives live on the node that created them — a problem for cross-node restores and
a single point of failure if that node is lost. This PR lays the groundwork for
replicating archives to S3-compatible external storage without affecting anyone who
does not opt in.

The core additions:

- **`CheckpointArchive` CRD** — one cluster object per archive flagged for external
  sync, giving the restore path something addressable to wait on.
- **`uploadToExternalStorage` policy field** — added to all four policy levels
  (global, namespace, pod, container), resolved with the same fallthrough logic as
  existing retention policies.
- **`recordCheckpointArchiveIfEnabled`** — wired into all five checkpoint-creation
  paths so a record is always created alongside the archive.
- **Deletion mirroring** — when a local archive is removed, its `CheckpointArchive`
  object is removed too, keeping records and disk in sync.
- **Cross-node restore gating** — `PodRestoreReconciler` waits for the archive to
  report `LocalAvailable` before starting the restore pod, preventing a race between
  restore and archive staging.

The design is intentionally inert: nothing uploads yet. The actual syncer lands as a
follow-on change against a CRD that already exists and is already wired in.

### 5. Volume snapshots for checkpoint/restore consistency

*[PR #133](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/133)

A checkpoint captures process state, not disk state. Restoring against a persistent
volume that has moved on since the checkpoint was taken gives you a process whose
memory disagrees with its files — a silent, hard-to-debug failure. This PR adds
opt-in CSI `VolumeSnapshot` capture at checkpoint time so that a restore can bring
memory and disk back to the same point.

Key design choices:

- **`VolumeSnapshotConfig`** opt-in block (`enabled`, `volumeSnapshotClassName`,
  `failurePolicy`, `readyTimeout`) added to `CheckpointScheduleSpec`,
  `ForensicSnapshotChainSpec`, and `PodRestoreSpec.volumeRestores`.
- **Identity labels** (`criu.org/{node,pod,container,checkpoint-archive}`) on every
  snapshot tie it back to its archive, which is essential for annotation- and
  event-triggered checkpoints that carry no status record.
- **`failurePolicy`** — `BestEffort` continues the checkpoint if a snapshot fails;
  `Require` aborts it.
- **`VolumeSnapshot`s addressed as unstructured objects** rather than through the
  external-snapshotter typed client, avoiding the version-pinning friction that the
  dependency bump in PR #115 had already demonstrated to be costly.

### 6. WorkloadCheckpoint and coordinated checkpointing

*[PR #138](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/138)

Single-container checkpointing is not enough for real workloads. A Deployment's
replicas share in-flight state, and checkpointing them sequentially produces
archives taken at different instants — inconsistent by construction.

The `WorkloadCheckpoint` CRD solves this in two steps:

**1. Workload-scoped checkpointing** — `spec.targetRef` names a Job, Deployment or
StatefulSet. A `WorkloadResolver` finds the pods via ownership (not label selectors,
to avoid accidentally capturing unrelated pods), checkpoints their containers
through the same kubelet path as the rest of the operator, and records which archive
landed on which node. A `failurePolicy` controls whether a partial failure fails the
whole operation.

**2. Coordinated freeze (`spec.coordinated`)** — when enabled, the operator builds a
full-mesh dependency map over the pods, delivers it over HTTP to a per-node agent,
and the agent installs it for CRIU's action-script hook. All members freeze
together at a consistent point rather than one at a time. This introduced new
components: a node-agent binary, an HTTP client in the controller, and a node-agent
DaemonSet plus coordinator Service in the Helm chart.

## Testing and CI

- **unit tests** — the controller-runtime fake client was vendored so the reconciler
  can be exercised without a live cluster; all trigger paths and edge cases are
  covered at this level.
- **integration tests** — skip cleanly when envtest assets are not installed rather
  than failing the build, so the test suite is usable in environments without a full
  Kubernetes toolchain.
- **e2e / BATS** — end-to-end tests for the `CheckpointSchedule` CRD were added in
  the same pull request as the feature, covering the full create-trigger-checkpoint-cleanup
  cycle against a real cluster.
- **CI changes** — a Go unit test job was added to run on every pull request. A
  separate build job for `cri-proxy` was wired in with path filters so it only runs
  when the proxy or its Dockerfile actually changes, keeping CI fast for unrelated
  changes.

## Current State

Five pull requests have been merged. The operator can now create checkpoints automatically via time, resource, event and annotation triggers, protect individual archives from garbage collection, restore containers through a `PodRestore` resource, and checkpoint entire workloads as one unit with optional coordinated freeze. Three pull requests are open and under review; once they land the operator will cover the full lifecycle — automated creation, consistent volume snapshots, retention with pinning, external replication, and restore.

| # | title | status |
| --- | --- | --- |
| [#101](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/101) | CheckpointSchedule CRD, controller and four checkpoint triggers | merged |
| [#108](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/108) | Checkpoint pinning via `.keep` marker files | merged |
| [#115](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/115) | PodRestore and cri-proxy — dependency bump and CI job (shared PR) | merged |
| [#107](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/107) | Fix nil pointer panic in `applyPolicies` when no CheckpointRestoreOperator exists | merged |
| [#106](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/106) | Downgrade transient metrics-not-found to an INFO log | merged |
| [#132](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/132) | CheckpointArchive CRD and external storage groundwork | open |
| [#133](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/133) | CSI volume snapshots for checkpoint/restore consistency | open |
| [#138](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/138) | WorkloadCheckpoint CRD and coordinated checkpointing | open |

## Challenges and Design Decisions

### restore vs checkpoint

Taking a checkpoint is one call to a kubelet endpoint; there is no equivalent API
for bringing an archive back. The restore has to reach the container runtime on the
node holding the archive — exactly what the operator is otherwise careful never to
do. **Radostin Stoyanov's** `cri-proxy` design solved this: a small node-side
component owns the runtime interaction, and the operator drives it through a
`PodRestore` resource instead of doing the restore itself. That kept the operator a
plain Kubernetes API client and confined node-level access to one narrow binary.

### resource thresholds

There is no correct default for a resource threshold. I spent a while trying to
justify a pair of numbers for "high CPU" before concluding that the right threshold
is a property of the workload, not of the operator: a batch job at 95% CPU is
healthy, a latency-sensitive service at 95% is already in trouble. So `upper` and
`lower` are optional with no default — an unset bound is not checked, rather than
checked against a number the user never chose. The sample manifest suggests memory
`upper: 80` and CPU `upper: 90` as a clearly tunable starting point. Thresholds are
percentages of the container's limit rather than absolute values, so a schedule stays
meaningful across differently-sized replicas, and containers with no limit are skipped.

### controller vs node trust boundary

The operator is a Kubernetes API client and should stay one. Every path that needs
to touch a node — the restore, the coordinated checkpoint agent — was designed as a
narrow node-side binary driven by a Kubernetes resource, not as a capability folded
into the operator itself. The `cri-proxy` and the coordinated checkpoint node-agent
both follow the same pattern: the operator delivers intent over HTTP or through a
resource, and the node-side component owns the privileged action. This keeps the
trust boundary explicit and auditable.

### Kubernetes dependency upgrades

Bumping `k8s.io/*` to v0.36.2 and controller-runtime to v0.24.1 for the PodRestore
PR was not mechanical. A major version bump on controller-runtime touched the manager
setup and the generated deepcopy artifacts, and every existing controller had to be
validated against the new client — not just the new code. The lesson carried forward:
the decision to address `VolumeSnapshot`s as unstructured objects in #133 was made
specifically to avoid pinning the operator's Kubernetes library versions against the
external-snapshotter's, which would create the same upgrade friction again.

### consistency across checkpoint paths

The operator has multiple checkpoint-creation paths: the schedule trigger, the
annotation trigger, the event trigger, the resource trigger, and the forensic
snapshot chain controller. Any new feature that records something at checkpoint time
— `CheckpointArchive` records, volume snapshots — has to be wired into every one of
those paths, not just the obvious ones. `recordCheckpointArchiveIfEnabled` in #132
and `snapshotVolumes` in #133 were both wired at all five call sites deliberately,
so the feature is consistent regardless of how the checkpoint was triggered.

## Acknowledgements

My deepest thanks go to **Radostin Stoyanov**, who mentored this project day to day.
He reviewed essentially every patch I wrote, and the reviews were the most valuable
part of my summer — he pushed me to split large changes into reviewable commits, to
justify design decisions rather than defend them, and to think about the trust
boundary between the operator and the node before writing code. The `cri-proxy`
design that unblocked the restore path was his, and much of how I now approach
Kubernetes controller work I learned directly from his feedback. He was patient with
my mistakes and consistently generous with his time.

Thanks also to my other mentors, **Adrian Reber** and **Prajwal Nadig**, and to the
CRIU community and Google Summer of Code for the opportunity.

## Future Work

**Coordinated checkpoint/restore of TCP connections
([issue #137](https://github.com/checkpoint-restore/checkpoint-restore-operator/issues/137)).**
The coordinated *checkpoint* side is implemented in
[#138](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/138) and
still under review; the TCP part remains open. For connections between containers,
within a Pod or across Pods, both endpoints must be frozen, checkpointed and resumed
together so neither side sends data or closes the connection while the other is
unavailable — and restoring across Pods also needs compatible IP addresses, ports and
network configuration.

## Resources

- [checkpoint-restore-operator](https://github.com/checkpoint-restore/checkpoint-restore-operator) — the project I worked on
- [CRIU](https://criu.org/) — Checkpoint/Restore In Userspace
- [criu-coordinator](https://github.com/checkpoint-restore/criu-coordinator) — coordinated checkpointing of related containers
- [Kubernetes checkpoint API reference](https://kubernetes.io/docs/reference/node/kubelet-checkpoint-api/)

Documentation I wrote in the operator repository:

- [`docs/checkpoint-schedules.md`](https://github.com/checkpoint-restore/checkpoint-restore-operator/blob/main/docs/checkpoint-schedules.md) — the CheckpointSchedule resource and its four triggers
- [`docs/workload-checkpoint.md`](https://github.com/checkpoint-restore/checkpoint-restore-operator/blob/main/docs/workload-checkpoint.md) — WorkloadCheckpoint and coordinated mode
- [`docs/retention_policy.md`](https://github.com/checkpoint-restore/checkpoint-restore-operator/blob/main/docs/retention_policy.md) — includes the `.keep` pinning convention from #108