# CNV — Clone VM


Clones an OpenShift Virtualization VM to a new VM in the same namespace using a KubeVirt `VirtualMachineClone`. The clone gets new MAC addresses and a new SMBIOS serial. The guest OS identity (hostname, static IPs, subscription registration) is copied as-is, so the clone is left stopped by default.

## Prerequisites

- An existing CNV VM to clone (see [CNV — Create RHEL VM](./openshift-cnv-create-vm.md))
- **OpenShift Credential** configured, with permission to manage VirtualMachines, VirtualMachineClones, snapshots and DataVolumes in the VM's namespace
- A storage class with CSI snapshot support (clones are built from a snapshot of the source)
- The `clone.kubevirt.io/v1beta1` API. On older clusters that only serve `v1alpha1`, add the extra var `clone_api_version: clone.kubevirt.io/v1alpha1` to the template.

## Survey prompts

| Prompt | Variable | Type | Required |
|--------|----------|------|----------|
| Source VM name | `vm_name` | text | Yes |
| VM NameSpace | `vm_namespace` | text | Yes |
| New VM name | `clone_name` | text | Yes. Must be a DNS-1123 label and not already in use |
| Start the clone? | `start_clone` | multiple choice (`no` / `yes`) | Yes |

## Job templates

| Template | Playbook | Description |
|----------|----------|-------------|
| OpenShift ǀ CNV ǀ Clone VM | [`openshift/cnv/clone.yml`](../cnv/clone.yml) | Creates a `VirtualMachineClone`, waits for it to finish, and optionally starts the new VM |

## Notes

- The source VM can be running or stopped. Cloning a running VM takes an online snapshot.
- Starting the clone on the same network as a running source can cause hostname collisions and duplicate RHSM registrations. Leave it stopped to reconfigure it first, or keep it as a cold copy.
- Clones stay in the source VM's namespace. After the next **OpenShift CNV Inventory** sync, a clone appears as `<namespace>-<new VM name>`.

## Related demos

| Demo | Description |
|------|-------------|
| ⎈ [CNV — Power On/Off/Restart](./openshift-cnv-power.md) | Start the clone later |
| ⎈ [CNV — Delete VM](./openshift-cnv-delete-vm.md) | Remove clones when finished |
