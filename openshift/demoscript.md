# OpenShift Virtualization Day-2 Demo Script

A walkthrough of everyday VM operations on OpenShift Virtualization (CNV), driven from Ansible Automation Platform job templates. It takes about 30–40 minutes, plus waiting for the scheduled jobs to fire.

The story: an operations team runs VMs on OpenShift and gets the same requests over and over: more disk, more CPU, a copy of a VM, console access for a contractor, nightly snapshots. Each one becomes a self-service job template with a survey. Requesters fill in a form, and AAP does the work with RBAC, logging and scheduling built in.

## Before the demo

1. Run **APD | Single demo setup** with `demo: openshift` to create the job templates.
2. Make sure the **OpenShift Credential** works (RHDP orders configure it for you).
3. Run **OpenShift | CNV | Install Operator** if OpenShift Virtualization isn't installed yet. It takes several minutes, so do it before the audience arrives.
4. Run **OpenShift | CNV | Create RHEL VM** with VM name `rhel9` and namespace `openshift-cnv`. The RHEL activation key and org ID can be placeholders if you won't run automation inside the guest.
5. Sync the **OpenShift CNV Inventory** source (Inventories > Ansible Product Demos Inventory > Sources). The VM appears as host `openshift-cnv-rhel9`.
6. Open two browser tabs: the AAP UI, and the OpenShift console at **Virtualization > VirtualMachines** (project `openshift-cnv`) with `rhel9` selected.

> Most templates ask for **VM name** (`rhel9`). The snapshot templates ask for an inventory **host pattern** instead (`openshift-cnv-rhel9`, or a wildcard like `openshift-cnv-rhel*`), because they can act on many VMs at once.

## Act 1 — Schedule a change for the maintenance window (start this first)

Scheduled jobs need a future time. Create them first so they fire while you run the rest of the demo.

**Talk track:** "Resizing often has to wait for a change window. Instead of someone logging in at 2 AM, we schedule it, and the revert too."

1. Launch **OpenShift | CNV | Schedule CPU/Memory Increase**:
   | Prompt | Value |
   |---|---|
   | VM name | `rhel9` |
   | Target vCPU count | `8` (a multiple of 4 for VMs made by Create RHEL VM) |
   | Target memory (GiB) | `12` |
   | Restart the VM if the change can't be applied live? | `yes` |
   | Run at | about 15 minutes from now, `YYYY-MM-DD HH:MM` |
   | Revert to current size at | about 15 minutes after that |
   | Timezone | your timezone |
2. Show the job output: it reports two schedule IDs. The revert schedule recorded the VM's *current* size (4 vCPU / 8 GiB).
3. Open **Templates > OpenShift | CNV | Add CPU/Memory > Schedules** and show both entries.

**Talk track:** "Schedules are ordinary AAP objects with RBAC and an audit trail, and they run the same Add CPU/Memory template you could launch by hand."

4. Launch **OpenShift | CNV | Schedule Snapshots**:
   | Prompt | Value |
   |---|---|
   | Action | `create` |
   | Server Name or Pattern | `openshift-cnv-rhel9` |
   | First run at | about 20 minutes from now |
   | Frequency | `hourly` (use `daily` in real life) |
   | Number of runs | `1` for the demo; blank means it runs forever |
   | Snapshots to keep per VM | `1` |
   | Retention delay | `10` |
5. Show the two schedules it created: one on **Create VM Snapshots** and a retention schedule on **Delete VM Snapshots**, 10 minutes later.

## Act 2 — Add storage without downtime

**Talk track:** "The app team needs another disk, and the VM can't go down."

1. Launch **OpenShift | CNV | Add storage**: VM name `rhel9`, Disk source `new`, Disk name `data-disk`, size `5`.
2. In the OpenShift console, open **rhel9 > Configuration > Storage**. The new disk is listed as hot-plugged, and the VM never stopped.
3. Optional: run it again with Disk source `existing` and the name of a PVC you created earlier.

## Act 3 — Snapshot before you touch anything

**Talk track:** "Before any change, take a snapshot. One template works for one VM or a whole fleet, picked by inventory pattern."

1. Launch **OpenShift | CNV | Create VM Snapshots** with the default `openshift-cnv-rhel9`.
2. Point out what the job does: stop the VM, snapshot it, start it again, and report the snapshot name.
3. In the OpenShift console, open **rhel9 > Snapshots** to show it.

> The **Patch CNV Workflow** builds on this: snapshot, patch, and restore automatically if patching fails. See [CNV — Patch Workflow](docs/openshift-cnv-patch-workflow.md).

## Act 4 — Clone a VM

**Talk track:** "QA wants a copy of this VM to test against."

1. Launch **OpenShift | CNV | Clone VM**: Source VM `rhel9`, New VM name `rhel9-clone`, Start the clone `no`.
2. Read out the warning in the job output: the guest's hostname, IPs and registrations are copied as-is. That's why the default leaves the clone stopped.
3. Show `rhel9-clone` in the VM list.

## Act 5 — Power operations

1. Launch **OpenShift | CNV | Power On/Off/Restart** with VM name `rhel9-clone` and action `start`.
2. Launch it again with VM name `rhel9` and action `restart`. Show the status change in the console.

**Talk track:** "Help desk staff can start, stop and restart VMs without OpenShift access. `force-stop` is there for a VM that's stuck."

## Act 6 — Temporary console access

**Talk track:** "A contractor needs console access to one VM, not cluster-admin and not the whole namespace."

1. Launch **OpenShift | CNV | Remote Console access**: VM name `rhel9`, Action `grant`, OpenShift username `demo-user`.

   > The demo system isn't set up with regular OpenShift users; you can only log in as `kubeadmin`. The job doesn't create users, so `demo-user` is just a name to grant access to: you can show the access being set up and removed, but not log in as that user.
2. The job output gives the direct console URL to send the user. In the OpenShift console, show **User Management > RoleBindings** in `openshift-cnv`: the user is bound to Role `vm-console-rhel9`, which allows the VNC and serial console of `rhel9` only, plus read-only VM listing so the web console page renders.
3. Launch it again with Action `revoke`. The RoleBinding is removed. The VM-scoped Role stays so it can be reused.

## Act 7 — Watch the schedules fire

Return to AAP once the scheduled times pass. Check **Views > Jobs**, or the job template's **Jobs** tab.

1. **Add CPU/Memory** ran at the scheduled time with `launch_type: scheduled`. The output says whether the change was applied live or the VM restarted. The console shows rhel9 at 8 vCPU / 12 GiB.
2. **Create VM Snapshots** ran from the snapshot schedule, then **Delete VM Snapshots** ran 10 minutes later and kept only the newest snapshot.
3. After the revert time, **Add CPU/Memory** ran again and put rhel9 back to 4 vCPU / 8 GiB.

## Act 8 — Snapshot housekeeping

1. Launch **OpenShift | CNV | Delete VM Snapshots** with the defaults (`openshift-cnv-rhel9`, keep `1`).
2. The output lists the snapshots it deleted, the ones it kept, and any it skipped. It never deletes snapshots that OpenShift creates and owns, such as the `tmp-snapshot-*` a VM clone restores from, so cleanup can't break a clone.

## Cleanup

- Sync the **OpenShift CNV Inventory** source so the clone is in inventory, then run **OpenShift | CNV | Delete VM** with host string `openshift-cnv-rhel9*` to remove both VMs.
- **OpenShift | CNV | Schedule Snapshots** with Action `remove` and the same pattern deletes both snapshot schedules.
- One-time CPU/memory schedules don't need cleanup after they run. To cancel one early, delete it under **Templates > OpenShift | CNV | Add CPU/Memory > Schedules**.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Survey rejects the vCPU count | It must be a multiple of the VM's cores × threads (4 for Create RHEL VM VMs) |
| Schedule job fails with "is in the past" | The time is read in the selected timezone; pick a future time |
| A new VM isn't found by a snapshot template | Sync the **OpenShift CNV Inventory** source first |
| CPU/memory change saved but not applied | The cluster couldn't hot-plug it; rerun with *Restart...?* `yes`, or restart the VM later |
| Create VM Snapshots fails on a clone that was never started | Its disks aren't bound until first boot; start the clone once, or exclude it from the pattern |

Per-template details are in [docs/](docs/); start with the [README](README.md#jobs).
