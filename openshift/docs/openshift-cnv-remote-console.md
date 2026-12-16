# CNV — Remote Console access


Grants or revokes one OpenShift user's VNC and serial console access to a single VM. An AAP job can't host an interactive console session, so instead the job creates a namespaced Role scoped to that one VM, binds it to the user, and prints the web console URL and the `virtctl` commands to connect. Run it again with `revoke` to remove the user's access.

## Prerequisites

- An existing CNV VM (see [CNV — Create RHEL VM](./openshift-cnv-create-vm.md))
- **OpenShift Credential** configured, with permission to manage Roles and RoleBindings in the VM's namespace
- Optional: read access to `consoles.config.openshift.io`, used only to print the web console URL. Without it, the URL shows a placeholder.
- The user needs an OpenShift login. To use the CLI they also need `virtctl`.

## Survey prompts

| Prompt | Variable | Type | Required |
|--------|----------|------|----------|
| VM name | `vm_name` | text | Yes |
| VM NameSpace | `vm_namespace` | text | Yes |
| Action | `console_action` | multiple choice (`grant` / `revoke`) | Yes |
| OpenShift username | `console_user` | text | Yes |

## Job templates

| Template | Playbook | Description |
|----------|----------|-------------|
| OpenShift ǀ CNV ǀ Remote Console access | [`openshift/cnv/console.yml`](../cnv/console.yml) | Creates or removes the per-VM console Role/RoleBinding for a user |

## What gets created

| Object | Name | Grants |
|--------|------|--------|
| Role | `vm-console-<vm>` | `get` on `virtualmachineinstances/vnc` and `/console` for this VM only; read-only `get/list/watch` on VMs so the web console can render the VM page |
| RoleBinding | `vm-console-<vm>-<user>` | Binds the Role to the user |

Revoke removes only the user's RoleBinding. The Role stays, because other users may still be bound to it.

## Related demos

| Demo | Description |
|------|-------------|
| ⎈ [CNV — Create RHEL VM](./openshift-cnv-create-vm.md) | Create VMs to manage with this playbook |
| ⎈ [CNV — Delete VM](./openshift-cnv-delete-vm.md) | Remove VMs when finished |
