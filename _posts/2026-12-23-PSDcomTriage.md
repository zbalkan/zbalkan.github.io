---
title: "Tuning Out DCOM Event ID 10016 Noise Without Going Blind"
tags:
  - SIEM
  - Log Analysis
  - DCOM
  - Event Log
  - Windows
header:
  image: /assets/images/dcom-eventviewer-sample.png
  caption: "I coulddn't find a sample on my own, so I found something online and redacted it. Oops."
galleryFilter:
  - url: /assets/images/dcom-eventviewer-filter.png
    image_path: /assets/images/dcom-eventviewer-filter.png
---

How many times have you opened the Windows System log and seen this?

```text
The application-specific permission settings do not grant Local Activation permission for the COM Server application with CLSID 
{GUID}
 and APPID 
{GUID}
 to the user DOMAIN\USERNAME SID (S-1-5-21-...-1001) from address LocalHost (Using LRPC) running in the application container ... SID (S-1-15-2-...-1797614741). This security permission can be modified using the Component Services administrative tool.
```

If you follow the message literally, it tells you to open Component Services ([dcomcnfg](https://learn.microsoft.com/en-us/windows/win32/com/enabling-com-security-using-dcomcnfg)), find the component, and grant the permission. Then you search for Event ID 10016, land on Microsoft's [KB4022522](https://learn.microsoft.com/en-us/troubleshoot/windows-client/application-management/event-10016-logged-when-accessing-dcom), and read the exact opposite: these events are logged "by design" when Windows components try one activation path first and fall back to another. Microsoft explicitly advises against taking ownership from TrustedInstaller or changing the ACLs.

The same events land in front of people with different questions. Regular and power users who open Event Viewer find a long list of 10016 warnings and wonder whether something on their machine is broken. Sysadmins troubleshooting an unrelated issue have to read past them, and the noise makes it harder to spot the events that belong to the actual problem. Security teams want to know whether a run of 10016 events is a sign of lateral movement or ordinary Windows behaviour, and the message text does not answer that.

So what happens in practice? Because nobody wants to spend their afternoon cross-referencing GUIDs in `regedit` and `dcomcnfg`, most teams just suppress Event ID 10016 globally in their SIEM or Event Viewer and move on.

## Why Blanket Suppression is a Bad Idea

Cutting noise is necessary, but muting an entire Event ID without checking what is actually firing means you also hide real problems that share the same ID:

- **Failed DCOM lateral movement ([MITRE T1021.003](https://attack.mitre.org/techniques/T1021/003/)):** If someone tries to abuse remote DCOM objects (`MMC20.Application`, `ShellWindows`, `ShellBrowserWindow`, `Excel.Application`, `WScript.Shell`, `BDEUILauncher`, etc.) and gets denied, Windows logs Event ID 10016 with the remote IP.
- **Per-user COM hijacking ([MITRE T1546.015](https://attack.mitre.org/techniques/T1546/015/)):** A CLSID registered under `HKU\<SID>_Classes\CLSID` shadowing a machine registration can trigger 10016 when permissions don't line up.
- **Unquoted server paths:** Legacy COM servers registered under `LocalServer32` with unquoted spaces.
- **Broken third-party apps and leftover callers:** Sometimes a third-party service is actually failing because its service account lacks Local Activation permissions. Other times, an uninstalled application left behind a scheduled task that keeps calling a dead CLSID.

Just like tuning a baseline or a SIEM ruleset, you shouldn't ignore everything blindly: you check each case, verify whether it is safe, and suppress only what you can justify.

## Automating the Check with PSDcomTriage

I got tired of doing the registry and ACL lookups manually, so I put together a read-only PowerShell module called [PSDcomTriage](https://github.com/zbalkan/PSDcomTriage) and published it to the [PowerShell Gallery](https://www.powershellgallery.com/packages/PSDcomTriage).

```powershell
Install-Module -Name PSDcomTriage -Scope CurrentUser
Import-Module -Name PSDcomTriage
```

The module never changes registry keys or DCOM permissions. When you run `Get-Dcom10016Report`, it reads the 10016 events from the local System log, groups duplicates into cases, and pulls the context from the local machine:

- **COM, WinRT, and PackagedCOM lookups:** Checks 64/32-bit CLSID and AppID keys, `PackagedCom` (MSIX/AppX), and `WindowsRuntime\ActivatableClassId` / `Server` keys (which show up with class names like `Windows.SecurityCenter.WscBrokerManager` and `AppID = Unavailable`).
- **Binary and ownership verification:** Resolves `LocalService` (including `ServiceDll` behind `svchost.exe`), `LocalServer32`, `DllSurrogate`, and `InprocServer32`. It checks if the key is owned by TrustedInstaller and verifies the binary's Authenticode signature.
- **ACL comparison:** Decodes the binary `LaunchPermission` / `AccessPermission` (or `Ole\Default*Permission`) descriptor into COM rights and checks if the caller is currently allowed. If you already fixed the permission last week, it flags the old events as `AlreadyRemediated` so you don't waste time on them.
- **User hives and AppContainers:** Checks loaded HKU hives for per-user CLSID overrides and resolves AppContainer SIDs to their display names.

## Running the Triage

If you want a quick summary of what is generating noise on a host:

```powershell
Get-Dcom10016Report |
    Select-Object Severity, RemediationType, Account, DisplayName, Rationale |
    Group-Object DisplayName |
    Sort-Object Count -Descending

Count Name                                      Group
----- ----                                      -----
   14 Windows Management and Instrumentation    {@{Severity=Info; RemediationType=Suppress; Account=DOMAIN\user; ...}}
    1 ImmersiveShell                            {@{Severity=Info; RemediationType=Suppress; Account=LOCAL SERVICE; ...}}
    1 PerAppRuntimeBroker                       {@{Severity=Info; RemediationType=Suppress; Account=DOMAIN\user; ...}}
    1 ShellServiceHost                          {@{Severity=Info; RemediationType=Suppress; Account=LOCAL SERVICE; ...}}
    1 WaaSProtectedSettingsProvider             {@{Severity=Info; RemediationType=Suppress; Account=NETWORK SERVICE; ...}}
    1 Windows.SecurityCenter.SecurityAppBroker  {@{Severity=Info; RemediationType=Suppress; Account=SYSTEM; ...}}
    1 Windows.SecurityCenter.WscBrokerManager   {@{Severity=Info; RemediationType=Suppress; Account=SYSTEM; ...}}
```

And if you only care about the cases that are not safe to suppress:

```powershell
Get-Dcom10016Report -Days 30 |
    Where-Object RemediationType -ne 'Suppress' |
    Format-List DisplayName, Classification, Severity, Rationale, Remediation
```

If you are running this on an RDS or multi-user box, add `-CollapseUsers` so ordinary user accounts get merged into a single case per component.

## Why Not Just Use Microsoft's XML Filter from KB4022522?

In KB4022522, Microsoft gives you a static XML query to paste into Event Viewer:

```xpath
(
  Data[@Name='param4'] and Data='{D63B10C5-BB46-4990-A94F-E40B9D520160}' and
  Data[@Name='param5'] and Data='{9CA88EE3-ACB7-47C8-AFC4-AB702511C276}' and
  Data[@Name='param8'] and Data='S-1-5-18'
)
```

There are a few problems with using that snippet as-is:

1. **Event Viewer's XPath limit (~32 predicates):** Event Viewer rejects custom view queries beyond roughly 32 boolean predicates, which is a separate ceiling from the [20-expression limit](https://learn.microsoft.com/en-us/windows/win32/wes/consuming-events) Microsoft documents for compound XPath queries outside a structured XML query. Writing `Data[@Name='param4']` and `Data='{GUID}'` uses 6 predicates per rule. Once you add more than 5 components, Event Viewer throws "The specified query is invalid". Writing `Data[@Name='param4']='{GUID}'` binds the name and value in one step and cuts predicate usage in half (3 per case), so the bound form fits about ten cases.
2. **Loose matching:** `Data[@Name='param4']` and `Data='{GUID}'` only checks that param4 exists and some `<Data>` node equals `{GUID}`.
3. **Outdated list:** It only covers 4 hardcoded GUIDs and completely misses WinRT classes (`param5='Unavailable'`) and domain/local user SIDs.
4. **Missing param8 checks:** One of the clauses in KB4022522 leaves out `param8` (the caller SID), which suppresses that CLSID for everyone instead of just the expected account.

## Creating a "Filtered DCOM 10016 Events" Custom View

Instead of writing the XML by hand, you can pipe the verified Suppress cases straight into `New-Dcom10016Filter`:

```powershell
Get-Dcom10016Report |
    Where-Object RemediationType -eq 'Suppress' |
    New-Dcom10016Filter |
    Set-Clipboard
```

Then open Event Viewer (`eventvwr.msc`), right-click *Custom Views -> Create Custom View...*, switch to the XML tab, check *Edit query manually*, and paste:

```xml
<QueryList>
  <Query Id="0" Path="System">
    <Select Path="System">
      *[System[Provider[@Name='Microsoft-Windows-DistributedCOM'] and (EventID=10016)]]
    </Select>
    <Suppress Path="System">
      *[System[Provider[@Name='Microsoft-Windows-DistributedCOM'] and (EventID=10016)]]
      and
      *[EventData[
        (Data[@Name='param4']='{8BC3F05E-D86B-11D0-A075-00C04FB68820}' and Data[@Name='param5']='{8BC3F05E-D86B-11D0-A075-00C04FB68820}' and Data[@Name='param8']='S-1-5-21-0000000000-00000000-0000000000-1001')
        or
        (Data[@Name='param4']='{2593F8B9-4EAF-457C-B68A-50F6B8EA6B54}' and Data[@Name='param5']='{15C20B67-12E7-4BB6-92BB-7AFF07997402}' and Data[@Name='param8']='S-1-5-21-0000000000-00000000-0000000000-1001')
        or
        (Data[@Name='param4']='{6B3B8D23-FA8D-40B9-8DBD-B950333E2C52}' and Data[@Name='param5']='{4839DDB7-58C2-48F5-8283-E1D1807D0D7D}' and Data[@Name='param8']='S-1-5-19')
        or
        (Data[@Name='param4']='{9EA82395-E31B-41CA-8DF7-EC1CEE7194DF}' and Data[@Name='param5']='{2ED83BAA-B2FD-43B1-99BF-E6149C622692}' and Data[@Name='param8']='S-1-5-20')
        or
        (Data[@Name='param4']='{C2F03A33-21F5-47FA-B4BB-156362A2F239}' and Data[@Name='param5']='{316CDED5-E4AE-4B15-9113-7055D84DCC97}' and Data[@Name='param8']='S-1-5-19')
        or
        (Data[@Name='param4']='Windows.SecurityCenter.WscDataProtection' and Data[@Name='param5']='Unavailable' and Data[@Name='param8']='S-1-5-18')
        or
        (Data[@Name='param4']='Windows.SecurityCenter.WscBrokerManager' and Data[@Name='param5']='Unavailable' and Data[@Name='param8']='S-1-5-18')
        or
        (Data[@Name='param4']='Windows.SecurityCenter.SecurityAppBroker' and Data[@Name='param5']='Unavailable' and Data[@Name='param8']='S-1-5-18')
        or
        (Data[@Name='param4']='Windows.SecurityCenter.WscCloudBackupProvider' and Data[@Name='param5']='Unavailable' and Data[@Name='param8']='S-1-5-21-0000000000-00000000-0000000000-1001')
      ]]
    </Suppress>
  </Query>
</QueryList>
```

{% include gallery id="galleryFilter" caption="The custom view's XML tab in Event Viewer, with *Edit query manually* checked and the generated query pasted" %}

Save it as Filtered DCOM 10016 Events. The output of `New-Dcom10016Filter` includes a `Select` block alongside the `Suppress` block, so the view collects every 10016 event and removes only the verified cases, which makes it a blocklist that errs on the side of visibility. If you have a specific detection hypothesis or are troubleshooting one component, an allowlist that selects only those cases gives a cleaner view, at the cost of hiding anything you did not anticipate. With the known OS noise gone, the view shows new or non-Windows 10016 events. The [source code](https://github.com/zbalkan/PSDcomTriage) and the [PowerShell Gallery package](https://www.powershellgallery.com/packages/PSDcomTriage) are both public, so you can review the classification logic before relying on its `Suppress` verdicts on your own hosts.
