# CNV — Add storage


Adds storage to an OpenShift Virtualization VM, either a new blank disk or an existing PersistentVolumeClaim. If the VM is running, the disk is hot-plugged (SCSI bus) and persisted to the VM spec with no restart. If the VM is stopped, the disk is added to the VM spec as a virtio disk and attaches at the next start.

## Prerequisites

- An existing CNV VM (see [CNV — Create RHEL VM](./openshift-cnv-create-vm.md))
- **OpenShift Credential** configured, with permission to manage VirtualMachines, DataVolumes and PVCs in the VM's namespace
- For an existing disk: the PVC must already exist in the VM's namespace

## Survey prompts

| Prompt | Variable | Type | Required |
|--------|----------|------|----------|
| VM name | `vm_name` | text | Yes |
| VM NameSpace | `vm_namespace` | text | Yes |
| Disk source | `disk_source` | multiple choice (`new` / `existing`) | Yes |
| Disk name | `disk_name` | text | No. Blank = `<vm>-disk-<timestamp>` (new) or the PVC name (existing) |
| New disk size (GiB) | `disk_size_gib` | integer | No (new disks only, default 10) |
| Storage class (new disk) | `storage_class` | text | No. Blank = cluster default |
| Existing PVC name | `existing_pvc_name` | text | Only when `disk_source` is `existing` |

## Job templates

| Template | Playbook | Description |
|----------|----------|-------------|
| OpenShift ǀ CNV ǀ Add storage | [`openshift/cnv/add_disk.yml`](../cnv/add_disk.yml) | Creates a blank DataVolume (new) or verifies the PVC (existing), then hot-plugs or adds it to the VM |

## Notes

- New disks are blank. Partition and format them inside the guest before use.
- New DataVolumes are labeled `app: <vm name>`, matching the VM's own label.

## Related demos

| Demo | Description |
|------|-------------|
| ⎈ [CNV — Create RHEL VM](./openshift-cnv-create-vm.md) | Create VMs to manage with this playbook |
| ⎈ [CNV — Delete VM](./openshift-cnv-delete-vm.md) | Remove VMs when finished |
