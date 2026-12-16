# CNV — Power On/Off/Restart


Starts, stops, restarts or force-stops an OpenShift Virtualization VM and waits for the operation to finish. The VM must already exist; the job fails rather than creating an empty VM if the name is wrong.

## Prerequisites

- An existing CNV VM (see [CNV — Create RHEL VM](./openshift-cnv-create-vm.md))
- **OpenShift Credential** configured, with permission to manage VirtualMachines and VirtualMachineInstances in the VM's namespace

## Survey prompts

| Prompt | Variable | Type | Required |
|--------|----------|------|----------|
| VM name | `vm_name` | text | Yes |
| VM NameSpace | `vm_namespace` | text | Yes |
| Power action | `power_action` | multiple choice (`start` / `stop` / `restart` / `force-stop`) | Yes |

## Job templates

| Template | Playbook | Description |
|----------|----------|-------------|
| OpenShift ǀ CNV ǀ Power On/Off/Restart | [`openshift/cnv/power.yml`](../cnv/power.yml) | Changes the VM's power state and waits for it to settle |

## Behavior

| Action | What happens |
|--------|--------------|
| `start` | Starts the VM and waits until it's running. Already running = no change. |
| `stop` | Graceful guest shutdown, then waits until stopped. Already stopped = no change. |
| `restart` | Restarts a running VM and waits for a new instance to be running. Fails if the VM is stopped; use `start` instead. |
| `force-stop` | Stops with a grace period of 0 (like pulling the power). Also frees a VM stuck in *Stopping*. |

The VM's IP address can change after a stop/start or restart on the pod network. Sync the **OpenShift CNV Inventory** source before running jobs that connect to the VM.

## Related demos

| Demo | Description |
|------|-------------|
| ⎈ [CNV — Add CPU/Memory](./openshift-cnv-cpu-memory.md) | Changes that need a restart can be applied later with this job |
| ⎈ [CNV — Create RHEL VM](./openshift-cnv-create-vm.md) | Create VMs to manage with this playbook |
