# Palo Alto SOC Response — Block IP


Security operations automation on the Palo Alto firewall from the [Palo Alto Firewall Demo](./network-panos-workflow.md): look up a suspect IP, then block it at the firewall. The same workflow runs whether an analyst launches it from a survey, Event-Driven Ansible launches it from a SIEM alert, or an AI agent calls it through the AAP MCP server.

For a plain-language explanation and presenter script, see the [SOC demo script](../panos/demoscript.md).

## Workflow

```mermaid
graph LR
  A["🚨 SIEM alert"] --> B["⚡ EDA rulebook"]
  C["🧑‍💻 Analyst survey"] --> W
  B --> W
  subgraph W["SOC Block IP Response"]
    D["🔎 Enrich IP"] --> E["⛔ Block IP"]
  end
  E --> F["🔥 Firewall commit"]
  D -. "open incident" .-> T["🎫 OpenFlake / ServiceNow"]
  E -. "work notes + resolve" .-> T
```

1. **Enrich IP** — Reads the firewall: is the IP already blocked, does it have active sessions, which security rule does its traffic to the web server match?
2. **Block IP** — Creates an address object for the IP tagged `apd-blocked`, records the incident ID and requester on it, and commits. A dynamic address group (`APD-Blocked-IPs`) picks up every tagged object, and two deny rules at the top of the rulebase drop traffic to and from the group.

**Ticketing (optional).** When the **OpenFlake** credential is filled in, Enrich IP opens an incident with its findings and passes the number (`soc_ticket_number`) to Block IP, which adds the result as work notes and resolves it. Block IP run on its own opens its own incident. The playbooks use `servicenow.itsm.incident`, so a ServiceNow instance works the same way through a credential that sets `SN_HOST`, `SN_USERNAME` and `SN_PASSWORD`. If the credential still says `REPLACEME`, ticketing is skipped; if OpenFlake errors, the job prints a note and carries on. Set `soc_ticket_enabled: false` to turn it off.

Unblocking deletes the IP's address object. The group can be empty, and concurrent blocks never overwrite each other, because no step reads and rewrites a shared list.

## Prerequisites

- The [Palo Alto Firewall Demo](./network-panos-workflow.md) workflow has run, so the firewall, web server and **Palo Alto Firewall Admin** credential are in place
- Run APD setup with the network category to create the templates below
- For tickets: install [OpenFlake](../../infrastructure/docs/openflake.md) with **Infrastructure ǀ OpenFlake**, which fills in the **OpenFlake** credential
- For the EDA path: run **NETWORK ǀ Panos ǀ Setup SOC EDA Response** once. It needs the **AAP Credential** to be an AAP administrator, because it creates EDA objects

## Job templates

| Template | Playbook | Description |
|----------|----------|-------------|
| NETWORK ǀ Panos ǀ SOC Block IP Response (workflow) | — | Enrich IP, then Block IP. Accepts extra vars at launch so EDA can pass the alert |
| NETWORK ǀ Panos ǀ Enrich IP | [`network/panos/enrich_ip.yml`](../panos/enrich_ip.yml) | Block status, active sessions and matching rule for one or more IPs. Never fails the workflow |
| NETWORK ǀ Panos ǀ Block IP | [`network/panos/block_ip.yml`](../panos/block_ip.yml) | Block or unblock IPs; commits only when something changed |
| NETWORK ǀ Panos ǀ Setup SOC EDA Response | [`network/panos/setup_soc_eda.yml`](../panos/setup_soc_eda.yml) | Creates the EDA project, decision environment, token-protected event stream and rulebook activation, and saves the stream URL/token to the **SIEM Event Stream** credential |
| NETWORK ǀ Panos ǀ Simulate SIEM Alert | [`network/panos/simulate_alert.yml`](../panos/simulate_alert.yml) | Posts a sample alert to the event stream, standing in for Splunk, QRadar or an EDR |

Rulebook: [`extensions/eda/rulebooks/panos_block_ip_alert.yml`](../../extensions/eda/rulebooks/panos_block_ip_alert.yml). High and critical alerts with a `src_ip` launch the workflow, throttled to once per IP every 5 minutes. Other alerts are logged and ignored.

## Survey prompts (Block IP)

| Prompt | Variable | Notes |
|--------|----------|-------|
| IP addresses | `panos_block_ips` | Comma-separated IPs or CIDRs. Wider than /24 (IPv4) or /48 (IPv6) is refused |
| Action | `panos_block_action` | `block` / `unblock` |
| Incident / ticket ID | `panos_incident_id` | Required to block; stored on the firewall object and the commit description |
| Reason | `panos_block_reason` | Optional |
| Commit changes? | `panos_commit` | `false` stages the change without committing |

Private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), loopback and link-local are refused, so a mistake can't cut off the demo's own network. Override `panos_block_protected_networks` to change this.

## Why it matters

- **One-off SOC actions without firewall access.** Analysts fill in an IP and an incident number; AAP holds the firewall credential and logs who did what.
- **Detect → enrich → contain.** EDA turns a SIEM alert into a firewall block in seconds, with the same audited workflow an analyst would run.
- **Safe to automate.** Input checks, idempotent changes, and a commit only when something changed mean repeated or concurrent alerts don't cause churn.
- **Ready for AI agents.** An agent using the AAP MCP server can find and launch this workflow; AAP enforces RBAC and records the run.

## Presenter walkthrough

1. **Show it works today.** Open the web server at `http://<panos_fw_public_ip>` (from the Demo Firewall Workflow output). Find your own public IP (e.g. search "what is my ip").
2. **Analyst path.** Launch **NETWORK ǀ Panos ǀ SOC Block IP Response** with your public IP and incident `INC0001`. Show the Enrich IP output (your session, the matching `Ingress to Web Site` rule), then Block IP's output. Refresh the web page: it no longer loads.
3. **Show the firewall.** In the PAN-OS UI: **Objects > Addresses** shows `apd-blocked-<ip>` with the incident in its description; **Policies > Security** shows the two `APD Block List` rules at the top; **Monitor > Traffic** shows your denied requests.
4. **Unblock.** Launch **NETWORK ǀ Panos ǀ Block IP** with action `unblock`. The page loads again.
5. **Event-driven path.** (Run **Setup SOC EDA Response** beforehand.) Launch **NETWORK ǀ Panos ǀ Simulate SIEM Alert** with your public IP and severity `high`. Show the rulebook activation's history in **Automation Decisions > Rulebook Activations**, then the workflow run it launched. The web page is blocked again, with no human in the loop.
6. **Severity gate.** Simulate a `low` alert for another IP: the activation logs it and nothing runs.
7. **Clean up.** Unblock your IP before ending the demo.

## Talking points

- The block list is a tag, not a hand-edited group. Many alerts at once can't race each other, and an empty block list is valid.
- Every object carries the incident ID and the AAP user and job that created it, so the firewall itself shows why an IP is blocked.
- The event stream sits behind AAP's gateway with a token. The SIEM needs no access to EDA internals and no extra ports.
- The same playbooks work on Panorama-managed firewalls with the collection's `device_group` options.

## Related demos

| Demo | Description |
|------|-------------|
| 🔥 [Palo Alto Firewall Demo](./network-panos-workflow.md) | Builds the firewall, web server and rules this demo uses |
| ⚡ [Config drift with EDA](../../infrastructure/docs/config-drift-eda.md) | Another event-driven remediation pattern, using Kafka |
