# CNV — Delete VM Snapshots


Deletes OpenShift Virtualization VM snapshots for every VM that matches a host pattern. It can delete one named snapshot, or keep each VM's newest *N* snapshots and delete the rest. The default keeps the newest one; 0 deletes all of them. Only snapshots taken of the matched VMs are touched, and the VMs keep running.

## Prerequisites

- Existing CNV VMs with snapshots (see [CNV — Patch Workflow](./openshift-cnv-patch-workflow.md) or the **Create VM Snapshots** job)
- **OpenShift Credential** configured, with permission to list and delete `VirtualMachineSnapshot` objects in the VM's namespace
- The VMs in the **Ansible Product Demos Inventory** (synced from the OpenShift CNV Inventory source)

## Survey prompts

| Prompt | Variable | Type | Required |
|--------|----------|------|----------|
| Server Name or Pattern | `_hosts` | text | Yes. Inventory host pattern, default `openshift-cnv-rhel9`; patterns like `openshift-cnv-rhel*` also work |
| VM NameSpace | `vm_namespace` | text | Yes |
| Snapshots to keep (newest) | `snapshot_keep` | integer | Yes (default 1). `0` deletes all |
| Snapshot name | `snapshot_name` | text | No. If set, only this snapshot is deleted |

## Job templates

| Template | Playbook | Description |
|----------|----------|-------------|
| OpenShift ǀ CNV ǀ Delete VM Snapshots | [`openshift/cnv/snapshot.yml`](../cnv/snapshot.yml) | Runs the `demo.openshift.snapshot` role with `snapshot_operation: delete` |

The job output lists, per VM, which snapshots were deleted and which were kept.

## Related demos

| Demo | Description |
|------|-------------|
| ⎈ [CNV — Patch Workflow](./openshift-cnv-patch-workflow.md) | Takes snapshots before patching and restores on failure |
| ⎈ [CNV — Create RHEL VM](./openshift-cnv-create-vm.md) | Create VMs to manage with this playbook |
