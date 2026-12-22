# Demo Script: SOC Block IP Response

This demo builds on the [Palo Alto Firewall Demo](README.md). It shows one security action, blocking a malicious IP address on a Palo Alto firewall, carried out three ways:

1. **One-off, by hand.** An analyst clicks a button in AAP. They don't log in to the firewall, click through the PAN-OS GUI or need to know firewall syntax.
2. **As a standard procedure.** A workflow always looks up an IP before blocking it, the same way every time, and records who did it and why, including an incident ticket in the ITSM tool.
3. **Fully automatic.** A SIEM spots an attack and sends an alert. Event-Driven Ansible (EDA) decides it is serious and blocks the IP in about a minute, with no human involved.

For variables, safety checks and design details, see the [SOC Response reference](../docs/network-panos-soc-response.md).

## The business message

Ansible connects security tools a company already owns, such as its SIEM, its firewall and its ITSM (ticketing) system. It turns the steps a SOC follows into automation, from "an analyst clicks a button" up to "it handles itself." Response time drops from however long it takes someone to notice and act down to seconds. Every action is logged, controlled by role-based access and easy to undo.

This covers three common security automation requests:

| Customer ask | Where the demo shows it |
|--------------|-------------------------|
| SOAR-style response | A SIEM alert triggers an automatic block through EDA |
| One-off SOC actions | Analysts run **Enrich IP** or **Block IP** from a survey |
| Security tool orchestration | SIEM → EDA → AAP workflow → firewall → ITSM ticket, with no custom glue code |

## The job templates in plain terms

### 1. NETWORK ǀ Panos ǀ Enrich IP: "Who is this, and are they already in?"

An analyst gets an alert about a suspicious IP address. Before acting, they want context. This job asks the firewall three questions:

- Is this address already blocked?
- Does it have connections open right now?
- Which firewall rule would currently let it through?

It changes nothing on the firewall. It just answers the analyst's first question: "Should I worry about this?"

If OpenFlake is installed, it also **opens an incident** (for example `INC0000002`) with those findings in the description, so the investigation is on record before anything is changed.

### 2. NETWORK ǀ Panos ǀ Block IP: "Shut the door."

This job adds the IP to a block list on the firewall and saves (commits) the change. Two deny rules sit at the top of the firewall's rule list: one stops the address getting in, the other stops anything inside talking out to it.

- The same job can **unblock** an address.
- Each block records the incident number and reason on the firewall, so there is an audit trail.
- Running it twice does no harm. An address that is already blocked is left alone, and the firewall is only committed when something changed.
- Private and internal address ranges are refused, so a typo can't cut off the demo's own network.
- If OpenFlake is installed, it writes what it did to the incident and **resolves** it. Run on its own, it opens a new incident first, so every block or unblock has a ticket.

### 3. NETWORK ǀ Panos ǀ SOC Block IP Response (workflow): "The standard procedure."

This workflow chains the first two together: look up the IP and open a ticket, then block it and close the ticket. It is the repeatable playbook a SOC would follow every time. An analyst can click it, EDA can launch it automatically, and an AI agent could call it through the AAP MCP server.

### 4. NETWORK ǀ Panos ǀ Setup SOC EDA Response: "Hire the night-shift watcher."

This is a one-time setup step. It creates a web address (an EDA event stream) that a SIEM such as Splunk can send alerts to. It also starts an EDA rulebook that watches that address around the clock, with these rules:

- High or critical alert → run the workflow and block the IP.
- Lower severity → log it and take no action.
- The same IP alerting repeatedly → act once every 5 minutes, not over and over.

It saves the event stream's URL and token to the **SIEM Event Stream** credential, so the simulator (or a real SIEM) knows where to send alerts.

### 5. NETWORK ǀ Panos ǀ Simulate SIEM Alert: "Pretend to be Splunk."

The demo doesn't need a real SIEM. This job sends the same kind of alert a SIEM would send, for example "SSH brute force from 198.51.100.42, severity high." It is the button you press on stage to set off the automatic response.

## How it fits together

```mermaid
graph LR
  A["🚨 Simulate SIEM Alert<br/>(stand-in for Splunk)"] --> B["⚡ EDA event stream<br/>+ rulebook"]
  C["🧑‍💻 Analyst"] --> W
  B -- "high / critical" --> W
  B -. "low / medium:<br/>log only" .-> X["📝 Activation log"]
  subgraph W["SOC Block IP Response workflow"]
    D["🔎 Enrich IP"] --> E["⛔ Block IP"]
  end
  E --> F["🔥 Palo Alto firewall<br/>block list + commit"]
  D -. "open incident" .-> T["🎫 OpenFlake ITSM"]
  E -. "work notes + resolve" .-> T
```

### What about OpenFlake?

[OpenFlake](../../infrastructure/docs/openflake.md) is a lightweight ITSM with a ServiceNow-compatible API, running on the demo's OpenShift cluster. The playbooks use the standard `servicenow.itsm` collection, so pointing them at a real ServiceNow instance only means changing the credential. Ticketing is optional: without OpenFlake, the demo runs the same and simply skips the ticket.

## Before the demo

Do these in order on a fresh environment. Steps 1–5 take about 40 minutes, mostly waiting for the firewall to boot.

1. **Subscribe to the firewall image.** In AWS Marketplace, subscribe to "VM-Series Next-Gen Virtual Firewall w/Advanced Threat Prevention (PAYG)" (details in the [Palo Alto Firewall Demo prerequisites](README.md#aws-account-prerequisites)). Approval takes about five minutes; the firewall deploy fails without it.
2. **Create the job templates.** Run **APD ǀ single-demo setup** with the `network` category. This creates the firewall templates, the SOC templates, the SOC workflow and the credentials they use. For tickets, also run it with the `infrastructure` category, which creates **Infrastructure ǀ OpenFlake**. Do this **before** step 4 (see the warning below).
3. **Optional, for tickets: install OpenFlake.** Run **Infrastructure ǀ OpenFlake** (or **Infrastructure ǀ AWS - Deploy Shared Services**). It fills in the **OpenFlake** credential, which Enrich IP and Block IP already use. Without it the demo runs the same, just without tickets. Its URL, username and password are printed at the end of that job.
4. **Deploy the firewall.** Run **NETWORK ǀ Panos ǀ Demo Firewall Workflow** (about 25 minutes). It creates the firewall, bastion and web server, and fills in the **Palo Alto Firewall Admin** and **Palo Alto Bastion** credentials.
5. **Set up the automatic response.** Run **NETWORK ǀ Panos ǀ Setup SOC EDA Response** once. Check that **Automation Decisions > Rulebook Activations** shows `panos_soc_block_ip` as **Running**.
6. **Gather what you'll show.** Find the firewall's public IP (`panos_fw_public_ip` in the extra variables of the last workflow job) and your own public IP (search "what is my ip"). If you installed OpenFlake, log in and open **Incidents** in a browser tab.
7. **Optional dry run.** Launch **NETWORK ǀ Panos ǀ Simulate SIEM Alert** with a documentation IP such as `198.51.100.10` and severity `high`. Confirm the workflow runs and an incident is opened and resolved, then unblock the IP with **NETWORK ǀ Panos ǀ Block IP** (action `unblock`).

> [!WARNING]
> Re-running the network setup resets the **Palo Alto Firewall Admin** and **Palo Alto Bastion** credentials to `REPLACEME`. Those values come from the Demo Firewall Workflow, which can't simply be re-run once the instances exist. Run the setup **before** deploying the firewall, or be prepared to clean up and redeploy.
>
> Re-running the setup also resets the **SIEM Event Stream** credential. Just run **Setup SOC EDA Response** again afterwards; it notices the mismatch and issues a fresh token.

## Giving the demo

### Part 1: Analyst path (one-off SOC action)

1. Open `http://<panos_fw_public_ip>` in a browser. The web server's page loads.
2. Launch **NETWORK ǀ Panos ǀ SOC Block IP Response**. Enter your public IP and incident `INC0001`.
3. Open the **Enrich IP** job output. Point out that it found your session, that the IP isn't blocked yet, and the rule that allowed it (`Ingress to Web Site`).
4. Open the **Block IP** job output. Point out the incident ID and that the firewall was committed.
5. Refresh the web page. It no longer loads ⛔
6. In OpenFlake, open the new incident (its number is in both job outputs). The description holds the Enrich IP findings, the work notes say what was blocked and committed, and the state is **Resolved**.

**Say:** "The analyst never touched the firewall or the ticketing tool. AAP held the credentials, checked the input, and recorded who blocked what, and why, in both AAP and the incident."

### Part 2: Show the firewall

Log in to the PAN-OS UI at `https://<panos_fw_mgmt_ip>`:

- **Objects > Addresses** shows `apd-blocked-<your-ip>`, with the incident ID in its description.
- **Policies > Security** shows the two **APD Block List** rules at the top.
- **Monitor > Traffic** shows your denied requests.

### Part 3: Unblock

Launch **NETWORK ǀ Panos ǀ Block IP** with your IP and action `unblock`. Refresh the web page; it loads again.

**Say:** "Containment is reversible, and the undo is just as controlled and audited."

### Part 4: Event-driven path (no human in the loop)

1. Launch **NETWORK ǀ Panos ǀ Simulate SIEM Alert** with your public IP and severity `high`.
2. Open **Automation Decisions > Rulebook Activations > panos_soc_block_ip > History** to show that the alert arrived and the rule fired.
3. In **Automation Execution > Jobs**, open the **SOC Block IP Response** workflow that EDA launched. Its extra variables include the original alert and an incident ID taken from the alert.
4. Refresh the web page. It is blocked again, roughly a minute after the alert was sent.
5. In OpenFlake, show the incident EDA's workflow opened and resolved. Its description references the SIEM alert ID.

**Say:** "Same workflow, same guardrails, same audit trail. The only difference is that the SIEM started it instead of a person, and the ticket is already resolved by the time anyone looks."

### Part 5: Severity gate

Simulate a `low` or `medium` alert for a different IP. The activation log shows `No action for medium alert from <ip>`, and no workflow runs.

**Say:** "You decide which alerts justify automatic containment. Everything else stays with a human."

### Part 6: Clean up

Unblock your IP with **NETWORK ǀ Panos ǀ Block IP** (action `unblock`) before you finish.

## Talking points

- **Faster response.** In testing, a high-severity alert went from SIEM to blocked IP in about 75 seconds, with no analyst involved.
- **Use what you already own.** Any SIEM or EDR that can send a webhook can trigger this. The event stream sits behind AAP's gateway with a token, so no extra ports or EDA access are needed.
- **Safe to automate.** Input checks, a protected-network list, idempotent changes and commit-only-on-change mean repeated or simultaneous alerts don't cause churn or outages.
- **Tickets without typing.** The incident is opened with the evidence and resolved with the result automatically, so the ITSM record is complete and accurate.
- **Audit built in.** The firewall object carries the incident ID, AAP user and job, so even the firewall shows why an IP is blocked.
- **Ready for AI agents.** An AI assistant using the AAP MCP server can find and launch this workflow, and AAP still enforces RBAC and records the run.
- **Scales up.** The same playbooks work on Panorama-managed firewalls via the collection's `device_group` options.

## Troubleshooting

| Symptom | Cause and fix |
|---------|---------------|
| Simulate SIEM Alert fails with "Missing event stream URL/token" | Run **Setup SOC EDA Response**, and make sure the **SIEM Event Stream** credential is attached to the template |
| Alert is accepted but no workflow starts | Check that the severity is `high` or `critical`, and that the same IP hasn't alerted in the last 5 minutes. Check the activation is **Running** |
| Block or Enrich IP can't reach the firewall | The **Palo Alto Firewall Admin** credential may have been reset to `REPLACEME` by re-running the network setup (see the warning above) |
| No incident appears in OpenFlake | The **OpenFlake** credential still says `REPLACEME`: run **Infrastructure ǀ OpenFlake**. The job output shows "Could not open an OpenFlake incident" with the reason; the firewall part still runs |
| **Configure Webserver** times out "during banner exchange" | The AAP cluster can't make outbound SSH connections, so it can't reach the web server through the bastion. Run the demo from an AAP environment that allows outbound SSH (port 22) |
