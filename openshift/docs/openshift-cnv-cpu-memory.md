# CNV — Add CPU/Memory


Changes the vCPU count and/or memory of an OpenShift Virtualization VM. The playbook patches the VM spec, then reads KubeVirt's `RestartRequired` condition:

- If the cluster applied the change live (hot-plug), you're done.
- If it couldn't, the change is saved and the survey's *Restart the VM...?* answer decides whether the VM restarts now (`yes`) or at its next restart (`no`, the default).

The playbook doesn't hard-code which changes can hot-plug, so it keeps working as KubeVirt's hot-plug support grows.

## Prerequisites

- An existing CNV VM (see [CNV — Create RHEL VM](./openshift-cnv-create-vm.md))
- **OpenShift Credential** configured, with permission to manage VirtualMachines and VirtualMachineInstances in the VM's namespace
- For live CPU/memory changes: the **LiveUpdate** VM rollout strategy enabled on the cluster. Without it, changes are saved and report `RestartRequired`.

## Survey prompts

| Prompt | Variable | Type | Required |
|--------|----------|------|----------|
| VM name | `vm_name` | text | Yes |
| VM NameSpace | `vm_namespace` | text | Yes |
| Target vCPU count | `vm_cpu_count` | integer | No. Blank = no change |
| Target memory (GiB) | `vm_memory_gib` | integer | No. Blank = no change |
| InstanceType | `vm_instancetype` | text | Only for InstanceType-based VMs |
| Restart the VM if the change can't be applied live? | `restart_if_required` | multiple choice (`no` / `yes`) | Yes |

Provide at least one of vCPU count or memory for custom-sized VMs.

## Job templates

| Template | Playbook | Description |
|----------|----------|-------------|
| OpenShift ǀ CNV ǀ Add CPU/Memory | [`openshift/cnv/cpu_memory.yml`](../cnv/cpu_memory.yml) | Patches CPU sockets and/or memory, then applies, restarts, or reports a pending restart |

## Behavior

| Change | Running VM | Notes |
|--------|------------|-------|
| CPU | Hot-plug when LiveUpdate is enabled | Scales `sockets`; the vCPU count must be a multiple of cores × threads |
| Memory | Hot-plug only if the VM uses `domain.memory.guest` | VMs using `resources.requests.memory` need a restart |
| InstanceType VMs | Switches `spec.instancetype` (e.g. `u1.medium` → `u1.large`) | CPU/memory can't be set directly on these VMs |

VMs built by **CNV — Create RHEL VM** have 4 cores × 1 thread per socket, so the vCPU count must be a multiple of 4 (4, 8, 12, …). They set memory through `resources.requests.memory`, so a memory change needs a restart.

## Related demos

| Demo | Description |
|------|-------------|
| ⎈ [CNV — Create RHEL VM](./openshift-cnv-create-vm.md) | Create VMs to manage with this playbook |
| ⎈ [CNV — Add storage](./openshift-cnv-add-disk.md) | Add storage to a VM |
