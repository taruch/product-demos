# CNV — Schedule CPU/Memory Increase


Schedules a one-time run of **OpenShift ǀ CNV ǀ Add CPU/Memory** for a later date and time, for example to grow a VM during a maintenance window. Optionally it also schedules a revert that puts the VM back to the size it has now, which is useful for a temporary increase such as month-end processing.

## Prerequisites

- An existing CNV VM (see [CNV — Create RHEL VM](./openshift-cnv-create-vm.md))
- The **OpenShift ǀ CNV ǀ Add CPU/Memory** job template (created by this demo's `setup.yml`)
- **AAP Credential** configured. It creates the schedule in AAP.
- **OpenShift Credential** configured. It reads the VM's current size for the revert.

## Survey prompts

| Prompt | Variable | Type | Required |
|--------|----------|------|----------|
| VM name | `vm_name` | text | Yes |
| VM NameSpace | `vm_namespace` | text | Yes |
| Target vCPU count | `vm_cpu_count` | integer | No. Blank = no change |
| Target memory (GiB) | `vm_memory_gib` | integer | No. Blank = no change |
| InstanceType | `vm_instancetype` | text | Only for InstanceType-based VMs |
| Restart the VM if the change can't be applied live? | `restart_if_required` | multiple choice (`no` / `yes`) | Yes |
| Run at (YYYY-MM-DD HH:MM) | `schedule_datetime` | text | Yes |
| Revert to current size at (YYYY-MM-DD HH:MM, optional) | `revert_datetime` | text | No. Must be later than *Run at* |
| Timezone | `schedule_timezone` | multiple choice | Yes |

Provide at least one of vCPU count, memory or InstanceType.

## Job templates

| Template | Playbook | Description |
|----------|----------|-------------|
| OpenShift ǀ CNV ǀ Schedule CPU/Memory Increase | [`openshift/cnv/schedule_cpu_memory.yml`](../cnv/schedule_cpu_memory.yml) | Creates one-time AAP schedules on **Add CPU/Memory** with the survey answers as `extra_data` |

## Behavior

- The schedule is named `Resize <namespace>/<vm> @ <time> <timezone>`, and the optional revert `Revert <namespace>/<vm> @ <time> <timezone>`.
- The revert reads the VM's size **when you launch this job**, and only reverts the values being changed.
- If *Run at* is already in the past, the schedule is deleted again and the job fails.
- The scheduled job applies the change the same way as running **Add CPU/Memory** by hand, including the *Restart* answer. See [CNV — Add CPU/Memory](./openshift-cnv-cpu-memory.md) for which changes apply live.
- View or cancel pending changes under **Templates → OpenShift ǀ CNV ǀ Add CPU/Memory → Schedules**.

## Related demos

| Demo | Description |
|------|-------------|
| ⎈ [CNV — Add CPU/Memory](./openshift-cnv-cpu-memory.md) | The job template this schedules |
| ⎈ [CNV — Schedule Snapshots](./openshift-cnv-schedule-snapshots.md) | Recurring snapshots on a schedule |
