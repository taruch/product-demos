# CNV — Schedule Snapshots


Creates, updates or removes a recurring AAP schedule that runs **OpenShift ǀ CNV ǀ Create VM Snapshots** for every VM matching a host pattern. It can add a retention schedule that runs **OpenShift ǀ CNV ǀ Delete VM Snapshots** a few minutes after each snapshot run, so only the newest *N* snapshots per VM are kept.

## Prerequisites

- Existing CNV VMs in the **Ansible Product Demos Inventory** (see [CNV — Create RHEL VM](./openshift-cnv-create-vm.md))
- The **Create VM Snapshots** and **Delete VM Snapshots** job templates (created by this demo's `setup.yml`)
- **AAP Credential** configured. It creates the schedules in AAP. The scheduled jobs use the OpenShift Credential already attached to those templates.

## Survey prompts

| Prompt | Variable | Type | Required |
|--------|----------|------|----------|
| Action | `schedule_action` | multiple choice (`create` / `remove`) | Yes |
| Server Name or Pattern | `_hosts` | text | Yes |
| VM NameSpace | `vm_namespace` | text | Yes |
| First run at (YYYY-MM-DD HH:MM) | `schedule_datetime` | text | For `create` |
| Frequency | `schedule_frequency` | multiple choice (`hourly` / `daily` / `weekly`) | Yes |
| Number of runs | `schedule_count` | integer | No. Blank = runs until removed |
| Timezone | `schedule_timezone` | multiple choice | Yes |
| Snapshots to keep per VM | `snapshot_retention` | integer | Yes. `0` = no retention schedule |
| Retention delay (minutes after each snapshot run) | `retention_offset_minutes` | integer | Yes (default 30; under 60 for hourly) |

## Job templates

| Template | Playbook | Description |
|----------|----------|-------------|
| OpenShift ǀ CNV ǀ Schedule Snapshots | [`openshift/cnv/schedule_snapshots.yml`](../cnv/schedule_snapshots.yml) | Creates/updates/removes recurring AAP schedules on the snapshot job templates |

## Behavior

- Schedules are named after the namespace and host pattern: `Snapshots <namespace>/<pattern>` and `Snapshot retention <namespace>/<pattern>`. Running `create` again with the same pattern and namespace **updates** them (new time, frequency or retention) instead of adding duplicates.
- `remove` deletes both schedules for that pattern and namespace. Existing snapshots are left alone.
- Setting *Snapshots to keep* to `0` on `create` removes an existing retention schedule.
- Weekly schedules repeat on the weekday of *First run at*. A first run in the past is fine for an open-ended schedule; AAP starts at the next occurrence. The job fails only if a limited *Number of runs* has no runs left.
- **Downtime:** **Create VM Snapshots** stops each running VM, takes the snapshot, then starts it again. Scheduled snapshots therefore restart the matched VMs on every run. Pick a time when that's acceptable.
- View the schedules under **Templates → OpenShift ǀ CNV ǀ Create VM Snapshots → Schedules** (and **Delete VM Snapshots → Schedules** for retention).

## Related demos

| Demo | Description |
|------|-------------|
| ⎈ [CNV — Delete VM Snapshots](./openshift-cnv-delete-snapshots.md) | The retention job, also usable on its own |
| ⎈ [CNV — Patch Workflow](./openshift-cnv-patch-workflow.md) | Snapshot, patch, and restore on failure |
| ⎈ [CNV — Schedule CPU/Memory Increase](./openshift-cnv-schedule-cpu-memory.md) | Schedule a resize |
