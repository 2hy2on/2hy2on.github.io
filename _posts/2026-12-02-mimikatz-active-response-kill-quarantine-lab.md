---
title: "Automating Mimikatz Containment with Wazuh Active Response (`kill-quarantine.ps1.cmd`)"
date: 2026-12-02
categories: [Security, SIEM]
tags: [wazuh, sysmon, mimikatz, active-response, powershell, detection-engineering, troubleshooting]
---

## 🎯 Summary

This post covers automating `mimikatz.exe` containment on a Windows 11 endpoint using Wazuh Active Response (`kill-quarantine.ps1.cmd` and `kill-quarantine.ps1`), along with troubleshooting directory-dependent Sysmon `Event ID 1` behavior (`\Downloads\` vs. `C:\Test\`).

## 🖥️ Environment

| Item | Details |
| :--- | :--- |
| **Endpoint** | Windows 11 VM (Sysmon, Wazuh Agent, `mimikatz.exe` test binaries) |
| **SIEM / SOAR** | Wazuh Manager / Indexer on GCP (optional Shuffle / TheHive integration) |
| **Active Response** | `kill-quarantine.ps1.cmd` wrapper & `kill-quarantine.ps1` script |
| **Focus** | Automated process kill + file quarantine and path/metadata notes |

## 🔀 Pipeline Flow

Figure: End-to-end event detection and automated kill-quarantine flow on Windows 11 and Wazuh

Running `mimikatz.exe` on Windows 11 generates Sysmon `Event ID 1`, which Wazuh Agent forwards to Wazuh Manager to match custom rule `100002` (`T1003`). Wazuh Manager then triggers Active Response on the agent via `kill-quarantine.ps1.cmd` → `kill-quarantine.ps1` to terminate the process and quarantine the binary.

## 🛠️ Active Response Setup & Steps

1. **Create the `.cmd` wrapper (`kill-quarantine.ps1.cmd`)**

   Placed under `C:\Program Files (x86)\ossec-agent\active-response\bin\kill-quarantine.ps1.cmd` so Wazuh Active Response launches PowerShell cleanly without profile overhead or execution policy blocks.

   ```bat
   @echo off
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\Program Files (x86)\ossec-agent\active-response\bin\kill-quarantine.ps1"
   ```

2. **Implement kill and quarantine logic in `kill-quarantine.ps1`**

   Saved under `C:\Program Files (x86)\ossec-agent\active-response\bin\kill-quarantine.ps1` to read the JSON payload from `[Console]::In.ReadLine()`, extract `processId` and `image`, force-stop the process, wait `500ms` for file handle release, move the binary to `C:\Quarantine\` with a `.quarantined` suffix, and log results or errors to `active-responses.log`.

   ```powershell
   $inputJson = [Console]::In.ReadLine()
   $logPath = "C:\Program Files (x86)\ossec-agent\active-response\active-responses.log"

   if (-not $inputJson) { exit 0 }

   try {
       $data = $inputJson | ConvertFrom-Json
       $alert = $data.parameters.alert

       $procId = $alert.data.win.eventdata.processId
       $imagePath = $alert.data.win.eventdata.image
       $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

       if ($procId) {
           $proc = Get-Process -Id $procId -ErrorAction SilentlyContinue
           if ($proc) {
               Stop-Process -Id $procId -Force -ErrorAction SilentlyContinue
               Add-Content -Path $logPath -Value "$timestamp [AR] Killed process PID=$procId ($imagePath)"
           }
       }

       if ($imagePath -and (Test-Path $imagePath)) {
           Start-Sleep -Milliseconds 500
           $fileName = Split-Path $imagePath -Leaf
           $destPath = "C:\Quarantine\$($fileName)_$(Get-Date -Format 'yyyyMMddHHmmss').quarantined"
           Move-Item -Path $imagePath -Destination $destPath -Force -ErrorAction SilentlyContinue
           Add-Content -Path $logPath -Value "$timestamp [AR] Quarantined file: $imagePath -> $destPath"
       }
   }
   catch {
       $errTime = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
       Add-Content -Path $logPath -Value "$errTime [AR-ERROR] $_"
   }
   ```

3. **Register `<command>` and `<active-response>` in `ossec.conf`**

   Configured the command and active response rule binding on Wazuh Manager for rule `100002`, ensured `C:\Quarantine` exists on the endpoint, and restarted `wazuh-manager` and `WazuhSvc` before testing `mimikatz.exe` from `\Downloads\`.

<div style="text-align: center;">
  <img src="/assets/img/posts/active-response-ossec-conf.png" style="width: 75%; border-radius: 10px; box-shadow: 0 4px 10px rgba(0,0,0,0.3); display: block; margin: 0 auto;" alt="Wazuh ossec.conf Active Response Configuration">
</div>

## 🚨 Troubleshooting

### 💡 `mimikatz.exe` Worked in `\Downloads\`, So Why Was `C:\Test\` Silent?

Running `mimikatz.exe` in `\Downloads\` worked on the first try, so I expected `C:\Test\` to behave the same way—yet `C:\Test\` produced no Sysmon `Event ID 1`. Checking `sysmonconfig.xml` under `<ProcessCreate>` showed path-specific inclusion rules (`\Downloads\`, `\Desktop\`, `\Temp\`, `\Appdata\Local\`, `C:\Users\Public\`), which explained why `C:\Test\` was left out.

- **Cause:** `<ProcessCreate>` inclusion rules restricted matching to specific directories such as `\Downloads\`, so `C:\Test\` did not emit `Event ID 1`.
- **Fix:** Add path-agnostic `<OriginalFileName>` and `<Image>` inclusion rules under `<ProcessCreate>` and reload Sysmon when path-independent `Event ID 1` logging is required.

## 🏁 Conclusion

Linking Wazuh rule `100002` to `kill-quarantine.ps1.cmd` and `kill-quarantine.ps1` automates process termination and binary quarantine to `C:\Quarantine\` upon `mimikatz.exe` detection.

<div style="text-align: center;">
  <img src="/assets/img/posts/active-response-quarantine.png" style="width: 75%; border-radius: 10px; box-shadow: 0 4px 10px rgba(0,0,0,0.3); display: block; margin: 0 auto;" alt="Quarantined Mimikatz Binary">
</div>

- Keep directory-based `Event ID 1` inclusion rules in mind when testing across paths like `\Downloads\` versus `C:\Test\`.