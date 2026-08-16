# GSoC 2026 Final Report — Rupam

project : https://summerofcode.withgoogle.com/programs/2026/projects/iGyBNWXX

mentors : **Radostin Stoyanov**, **Adrian Reber**, **Prajwal Nadig**

proposal: https://docs.google.com/document/d/1MVgEdcJo199HZV5a6rC9gdAIepxJ_NAQpgrVKXDN4rg/edit?usp=sharing



## overview

This project extends the [checkpoint-restore-operator](https://github.com/checkpoint-restore/checkpoint-restore-operator) to make it a complete checkpoint lifecycle manager. Administrators now declare both *when* checkpoints are created and *how long* they are kept as Kubernetes resources, with no custom scripting required.

The work introduces a `CheckpointSchedule` CRD with four independent trigger types (time, resource, event, annotation), checkpoint pinning to protect archives from garbage collection, a `WorkloadCheckpoint` CRD for whole-workload checkpointing with optional coordinated freeze, CSI volume snapshots for checkpoint/restore consistency, external S3-compatible storage groundwork via a `CheckpointArchive` CRD and a `checkpoint-syncer` DaemonSet, and a `PodRestore` CRD for the restore side. Five pull requests have been merged; three are open and under review.

## architecture

```
         Kubernetes resources
                  │
    ┌─────────────┼──────────────┬──────────────┐
    │             │              │              │
CheckpointSchedule  WorkloadCheckpoint  CheckpointArchive  PodRestore
                  │                                        │
                  └──────────────┬─────────────────────────┘
                                 │
                                 ▼
                            Controllers
                                 │
                    ┌────────────┴────────────┐
                    │                         │
               checkpoint                  restore
                    │                         │
                    ▼                         ▼
                 kubelet                  cri-proxy
                    ▲                         │
                    │ (coordinated            ▼
                    │  mode only)      restored workload
               node-agent
             + coordinator
               barrier
                    │
                 archives
                    │
            ┌───────┼──────────┐
            │       │          │
            GC   syncer     snapshots
                    │
                    S3
         (checkpoint-syncer DaemonSet
          reads CheckpointArchive records)
```

## introduction

CRIU (Checkpoint/Restore In Userspace) makes it possible to freeze a running
process tree, write its complete state to disk, and later restore it — on the same
machine or on a different one. Kubernetes 1.25 exposed this capability to
containers: the kubelet gained a `checkpoint` endpoint that produces a checkpoint
archive of a single container in a running pod. That primitive is what makes
higher-level behaviour possible in a cluster — moving a workload off a node that
is about to go away, cutting start-up time for slow-booting processes, or
capturing the state of a container before it is disrupted.

Turning that primitive into something operators can rely on requires more than a
single API call. Checkpoint archives are large, they accumulate on the node's local
disk, and something has to decide *when* a checkpoint should be taken in the first
place. The [checkpoint-restore-operator](https://github.com/checkpoint-restore/checkpoint-restore-operator)
already solved the first half of this problem: it watches the kubelet's checkpoint
directory and enforces retention policies, so a cluster does not run out of disk
space because of unbounded checkpoint archives. The second half — actually
*creating* checkpoints — was still entirely manual. An administrator had to call
the kubelet API by hand, or build custom scripting and cron jobs around it, with
no declarative representation of that intent anywhere in the cluster.

The goal of this project was to close that gap and make the operator a complete
checkpoint lifecycle manager: administrators declare both *when* checkpoints are
created and *how long* they are kept, as Kubernetes resources, with no custom
scripting required.

## work completed

### 1. CheckpointSchedule: automated policy-based checkpointing

*[PR #101](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/101) — merged 4 June 2026*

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

The reconciler ties these together and is registered with the manager alongside the
existing controllers. One correctness fix landed in the same series: a checkpoint
archive can be observed while the kubelet is still writing it, so the controller
had to learn to recognise an incomplete archive rather than treat it as valid.

### 2. checkpoint pinning: protecting archives from garbage collection

*[PR #108](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/108) — merged 17 June 2026*

Automated checkpointing made an existing gap sharper. Once checkpoints are created
by policy rather than by hand, they are also deleted by policy — and the retention
policies have no notion of an archive that matters more than the others. A
checkpoint taken at the moment a bug reproduced, or one being kept deliberately for
a migration, could be rotated away by the next garbage collection cycle.

This PR adds a `.keep` marker convention to pin an archive. Creating a sidecar file
next to the archive tells the garbage collector to skip it:

```console
# pin
touch /var/lib/kubelet/checkpoints/checkpoint-<pod>_<ns>-<container>-<timestamp>.tar.keep

# unpin
rm /var/lib/kubelet/checkpoints/checkpoint-<pod>_<ns>-<container>-<timestamp>.tar.keep
```

A file-based convention was chosen deliberately: it needs no new API surface, and it
can be driven by anything with access to the checkpoint directory — a human, a
sidecar, or a script — without going through the operator.

The implementation is two small helpers, `isCheckpointPinned` and
`partitionArchives`, which split a list of archives into deletable and pinned sets,
plus the wiring to honour that split in *every* deletion path rather than only the
common one. The resulting behaviour:

- pinned archives are never deleted — not by count rotation, size rotation, the
  per-file size limit, or orphan cleanup;
- they still count toward retention limits, so the operator stays aware of the space
  they occupy;
- if a limit cannot be met because every remaining candidate is pinned, the operator
  logs a warning naming them, rather than silently doing nothing;
- the garbage collector never creates or deletes `.keep` files — it is a read-only
  consumer of them;
- pin state is re-read on every cycle with no in-memory cache, so pinning or
  unpinning takes effect on the next pass.

One fix in the same area landed alongside: the GC's fsnotify handler had to learn to
ignore `.keep` files, since they appear in the watched directory but are not
archives themselves.

### 3. PodRestore: dependency and CI work on the restore path

*[PR #115](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/115) — merged 4 July 2026*

This pull request added the restore side of the lifecycle: a `PodRestore` CRD and
controller, and a node-side restore proxy (`cri-proxy`) that performs the restore
through the container runtime. The design and the bulk of the implementation here
are **Radostin Stoyanov's** — the API and controller, the proxy, the access
restrictions and archive hardening, the RBAC rule for the kubelet checkpoint API,
the walkthrough documentation, and two garbage-collection fixes (re-checking pins
under the pin mutex, and surviving fsnotify watcher failures).

My contribution to this PR was the groundwork that let it build and ship:

- **dependency bump** — `k8s.io/*` to v0.36.2 and controller-runtime to v0.24.1.
  The restore path needed APIs from the newer client, and a bump across a
  controller-runtime major version is not mechanical: it touched the manager setup
  and the generated deepcopy artifacts, and had to be validated against the whole
  existing controller set, not just the new code.

Working on this PR is also what surfaced a cluster prerequisite that cost me time
later and is worth recording: the kubelet checkpoint API returns `403` unless
`kube-apiserver-kubelet-client` is authorised to create `nodes/checkpoint`. Every
checkpoint path in this project depends on it.

### 4. CheckpointArchive and external storage groundwork

*[PR #132](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/132) — open*

Checkpoint archives live on the local disk of the node that produced them. That is
fine until you want to restore somewhere else: a restore targeting a different node
has nothing to read. It also means a node lost is a checkpoint lost. This PR lays
the CRD and controller-side groundwork for replicating archives to S3-compatible
external storage, deliberately without changing local behaviour for anyone who does
not opt in.

- A **`CheckpointArchive` CRD** — one record per archive whose policy opts into
  external sync. This gives the cluster an addressable object per archive, which is
  what makes both replication and cross-node restore expressible.
- An **`uploadToExternalStorage` policy field** on the global, namespace, pod and
  container policy specs, resolved container → pod → namespace → global with
  fallthrough on unset fields, matching how the operator's existing retention
  policies resolve.
- **`recordCheckpointArchiveIfEnabled`**, wired into all five checkpoint-creation
  call sites — the schedule, annotation, event and resource triggers, plus the
  forensic snapshot chain controller — so a record is created wherever a checkpoint
  is, not only on the paths I wrote.
- **Deletion mirroring** — `removeArchiveUnlessPinned` now also deletes the matching
  `CheckpointArchive` when it removes a local archive, so the records cannot drift
  away from what is on disk.
- **`ExternalStorageSpec`** (backend, bucket, endpoint, region, secretRef) on the
  operator spec: the configuration surface for the syncer component, unset by
  default and with no behavioural effect on its own.
- **Cross-node restore gating** — `PodRestoreReconciler` waits for a cross-node
  archive to report `LocalAvailable` before rendering the restore pod, so a restore
  cannot race ahead of the archive being staged locally.

The point of splitting it this way is that the whole surface is reviewable and
inert: nothing uploads anything yet, and the syncer that will do the uploading can
land as a separate change against a CRD that already exists.

### 5. Volume snapshots for checkpoint/restore consistency

*[PR #133](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/133) — open, fixes [#122](https://github.com/checkpoint-restore/checkpoint-restore-operator/issues/122)*

A checkpoint captures process state, not disk state. For any workload with a
persistent volume, restoring a checkpoint against a volume that has moved on since
the checkpoint was taken gives you a process whose memory disagrees with its files —
which is worse than not restoring at all, because it fails quietly. This PR
addresses that by capturing CSI `VolumeSnapshot`s at checkpoint time.

On the API side, a `VolumeSnapshotConfig` opt-in block (`enabled`,
`volumeSnapshotClassName`, `failurePolicy` of `BestEffort` or `Require`, and
`readyTimeout`) is wired into `CheckpointScheduleSpec`, `ForensicSnapshotChainSpec`
and — for the restore direction — `PodRestoreSpec.volumeRestores`. Captured
snapshots are recorded through `VolumeSnapshotRef`, and each snapshot carries
`criu.org/{node,pod,container,checkpoint-archive}` identity labels that tie it back
to its archive. Those labels matter for the triggers that produce archives with no
status record — annotation, event and on-demand checkpoints — where there would
otherwise be no way to associate a snapshot with what it belongs to.

The controller side is two functions with a clean split. `mountedPVCsForContainers`
is a pure eligibility filter: PVC-backed volumes only, skipping `emptyDir`,
`hostPath`, `configMap` and `secret`, scoped to the selected containers, and
deduplicating a PVC shared between them. `snapshotVolumes` then creates one
labelled `VolumeSnapshot` per eligible PVC, waits for `readyToUse` up to
`readyTimeout`, and honours the failure policy — `BestEffort` proceeds with the
checkpoint, `Require` fails it.

One deliberate implementation decision: `VolumeSnapshot`s are addressed as
unstructured objects rather than through the external-snapshotter's typed client.
Vendoring that client would pin the operator's Kubernetes library versions against a
second project's, which is exactly the kind of upgrade friction the dependency bump
in #115 had already shown to be expensive.

### 6. WorkloadCheckpoint and coordinated checkpointing

*[PR #138](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/138) — open*

Everything up to this point checkpoints one container at a time. But users do not
think in containers — they think in workloads, and a Deployment's replicas are not
independent: they hold open connections to each other. Checkpointing them one after
another gives you a set of archives taken at different instants, with in-flight
state between them that exists in one archive and not another.

The `WorkloadCheckpoint` CRD addresses the first half. You name a workload through
`spec.targetRef` — a Job, Deployment or StatefulSet — and a `WorkloadResolver`
resolves it to the exact pods that workload currently owns, via ownership rather
than a label selector, so it cannot accidentally capture unrelated pods that happen
to share labels. Their containers are checkpointed through the same kubelet path as
the rest of the project, and status records per replica which archive landed on
which node, along with resolved, checkpointed and failed counts. A `failurePolicy`
decides whether a partial failure fails the whole operation.

The second half is `spec.coordinated`. When set, the operator no longer fires the
group sequentially: it builds a full-mesh dependency map over the pods in the group,
delivers it over HTTP to a per-node agent, and the agent installs it for CRIU's
action-script hook so that the members of the group reach a consistent point
together instead of one at a time. This meant new moving parts beyond the operator —
a standalone node-agent binary that writes and clears the coordinator map and
ensures the action script is in place, an HTTP client in the controller for
delivering maps, and a node-agent DaemonSet plus a coordinator Service in the Helm
chart.

## testing and CI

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

## current state

Five pull requests have been merged. The operator can now create checkpoints automatically via time, resource, event and annotation triggers, protect individual archives from garbage collection, restore containers through a `PodRestore` resource, and checkpoint entire workloads as one unit with optional coordinated freeze. Three pull requests are open and under review; once they land the operator will cover the full lifecycle — automated creation, consistent volume snapshots, retention with pinning, external replication, and restore.

| # | title | status |
| --- | --- | --- |
| [#101](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/101) | CheckpointSchedule CRD, controller and four checkpoint triggers | merged 4 Jun 2026 |
| [#108](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/108) | Checkpoint pinning via `.keep` marker files | merged 17 Jun 2026 |
| [#115](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/115) | PodRestore and cri-proxy — dependency bump and CI job (shared PR) | merged 4 Jul 2026 |
| [#107](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/107) | Fix nil pointer panic in `applyPolicies` when no CheckpointRestoreOperator exists | merged 7 Jul 2026 |
| [#106](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/106) | Downgrade transient metrics-not-found to an INFO log | merged 7 Jul 2026 |
| [#132](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/132) | CheckpointArchive CRD and external storage groundwork | open |
| [#133](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/133) | CSI volume snapshots for checkpoint/restore consistency | open |
| [#138](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/138) | WorkloadCheckpoint CRD and coordinated checkpointing | open |

## challenges and design decisions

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

## acknowledgements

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

## future work

**Coordinated checkpoint/restore of TCP connections
([issue #137](https://github.com/checkpoint-restore/checkpoint-restore-operator/issues/137)).**
The coordinated *checkpoint* side is implemented in
[#138](https://github.com/checkpoint-restore/checkpoint-restore-operator/pull/138) and
still under review; the TCP part remains open. For connections between containers,
within a Pod or across Pods, both endpoints must be frozen, checkpointed and resumed
together so neither side sends data or closes the connection while the other is
unavailable — and restoring across Pods also needs compatible IP addresses, ports and
network configuration.

## resources

- [checkpoint-restore-operator](https://github.com/checkpoint-restore/checkpoint-restore-operator) — the project I worked on
- [CRIU](https://criu.org/) — Checkpoint/Restore In Userspace
- [criu-coordinator](https://github.com/checkpoint-restore/criu-coordinator) — coordinated checkpointing of related containers
- [Kubernetes checkpoint API reference](https://kubernetes.io/docs/reference/node/kubelet-checkpoint-api/)

Documentation I wrote in the operator repository:

- [`docs/checkpoint-schedules.md`](https://github.com/checkpoint-restore/checkpoint-restore-operator/blob/main/docs/checkpoint-schedules.md) — the CheckpointSchedule resource and its four triggers
- [`docs/workload-checkpoint.md`](https://github.com/checkpoint-restore/checkpoint-restore-operator/blob/main/docs/workload-checkpoint.md) — WorkloadCheckpoint and coordinated mode
- [`docs/retention_policy.md`](https://github.com/checkpoint-restore/checkpoint-restore-operator/blob/main/docs/retention_policy.md) — includes the `.keep` pinning convention from #108