---
title: "Monitoring Mimikatz Activity with Sysmon and Custom Wazuh Rules"
date: 2026-11-26
categories: [Security, SIEM]
tags: [wazuh, sysmon, mimikatz, detection-engineering, shuffle, thehive, gcp, troubleshooting]
---
## 🎯 Summary
This lab collects Windows 11 Sysmon telemetry in Wazuh, writes a custom rule to detect Mimikatz execution, connects alerts into Shuffle/TheHive workflows, and troubleshoots GCP integration/IP errors, clock drift, and alert verification issues.

---

## 🖥️ Environment

| Item | Details |
| --- | --- |
| Endpoint | Windows 11 VM (Sysmon + Mimikatz test) |
| Cloud / SIEM | GCP instances running Wazuh Manager |
| SOAR / Case Mgmt | Shuffle (`Webhook 1`, `SHA256-Hash`, `Virustotal v3 1`, Email) & TheHive (`TheHive 1`) |
| Focus | Telemetry flow, custom rule matching |

---

## 🔀 Pipeline Flow

<div style="text-align: center;">
  <img src="/assets/img/posts/flow.png" style="width: 75%; border-radius: 10px; box-shadow: 0 4px 10px rgba(0,0,0,0.3); display: block; margin: 0 auto;" alt="Telemetry and SOAR Flow">
  <p style="font-style: italic; font-size: 0.9rem; color: #666; margin-top: 8px;">Figure: End-to-end event, detection, enrichment, and case handling flow</p>
</div>

<div style="text-align: center;">
  <img src="/assets/img/posts/shuffle-workflow.png" style="width: 75%; border-radius: 10px; box-shadow: 0 4px 10px rgba(0,0,0,0.3); display: block; margin: 0 auto;" alt="Shuffle Workflow Canvas">
  <p style="font-style: italic; font-size: 0.9rem; color: #666; margin-top: 8px;">Figure: Shuffle workflow with Webhook 1, SHA256-Hash, Virustotal v3 1, Email, and TheHive 1</p>
</div>

The diagrams show the full flow from Windows 11 logs and Wazuh Manager on GCP into Shuffle, where automated steps like IOC lookup, alert, email, and case creation happen (`Webhook 1` → `SHA256-Hash` → `Virustotal v3 1`, branching to `Email` and `TheHive 1`). In this post, I focus on getting Sysmon logs into Wazuh, matching my custom rule, and fixing the problems I hit along the way.

---

## 🛠️ Brief Setup & Custom Rule

1. **Enable archive logging:** Turned on JSON archive logging in `/var/ossec/etc/ossec.conf` on the Wazuh Manager and restarted `wazuh-manager.service` so raw Sysmon events could be inspected in `/var/ossec/logs/archives/archives.json`.
2. **Enable archive forwarding in Filebeat:** Changed `archives.enabled` from `false` to `true` under the `wazuh` module in `/etc/filebeat/filebeat.yml` and restarted Filebeat so non-alert/archived events could also be shipped to the indexer for inspection.
3. **Add custom rule:** Added a custom rule in `/var/ossec/etc/rules/local_rules.xml` targeting Mimikatz activity and restarted `wazuh-manager.service`.

```xml
<group name="sysmon,mimikatz,">
  <rule id="100002" level="15">
    <if_group>sysmon_event1</if_group>
    <field name="win.eventdata.originalFileName" type="pcre2">(?i)mimikatz\.exe</field>
    <description>Mimikatz Usage Detected</description>
    <mitre>
      <id>T1003</id>
    </mitre>
  </rule>
</group>
```

## 🚨 Troubleshooting

### 💡 1. External IP Failed; GCP Internal IP Worked in TheHive Config
While setting up TheHive (`db.janusgraph` storage and search index configuration), trying an external IP—as seen in a walkthrough using a different cloud provider—did not work in my GCP setup, whereas switching to the GCP internal IP (`10.154.0.x`) resolved the connection.

- **Cause:** Cloud providers differ in how they handle networking and IP addresses, and using an external IP did not establish a working connection to the backend services in this GCP setup.
- **Fix:** Set the `hostname` entries to the GCP internal IP (`10.154.0.x`) with the matching cluster name, which got it working.

### 💡 2. Dashboard Returned "No Results" Due to Clock Drift
Searching `wazuh-alerts-*` in Discover with a relative time window like "Last 24 hours" returned **No Results** even after setting up Sysmon.

<img src="/assets/img/posts/wazuh-discover-no-results.png" alt="Wazuh Discover showing No Results for a sysmon query over Last 24 hours" width="600" />

- **Cause:** Clock skew on the Windows 11 VM meant event timestamps did not line up with the relative search time window as expected.
- **Fix:** Syncing the VM clock aligned the timestamps with the time range so matching events showed up in the dashboard.

## 🏁 Conclusion

Filtering for the custom rule confirmed that Mimikatz execution events came through with parsed Sysmon fields intact, and the alert eventually showed up in TheHive Alerts with severity H and tag T1003.

<img src="/assets/img/posts/thehive-t1003-alert.png" alt="TheHive Alerts showing Mimikatz detection with severity H and tag T1003" width="650" />

- Double-check reachable IPs, ports, and network boundaries when connecting SIEM, SOAR (Shuffle), and case management (TheHive) components on GCP.
- Keep VM clocks synced when testing time-sensitive queries, and verify custom rules by rule ID and parsed fields.