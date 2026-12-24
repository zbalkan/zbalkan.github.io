---
title: "Tuning Out DCOM Event ID 10016 Noise Without Going Blind"
tags:
  - Troubleshooting
  - Log Analysis
  - DCOM
  - Event Log
  - Windows
header:
  image: /assets/images/dcom-eventviewer-sample.png
  caption: "I couldn't find a sample on my own, so I found something online and redacted it. Oops."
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

If you follow the message literally, it tells you to open Component Services ([dcomcnfg](https://learn.microsoft.com/en-us/windows/win32/com/enabling-com-security-using-dcomcnfg)), find the component, and grant the permission. Then you search for Event ID 10016, land on Microsoft's [KB4022522](https://learn.microsoft.com/en-us/troubleshoot/windows-client/application-management/event-10016-logged-when-accessing-dcom), and read the opposite: these events are logged "by design" when Windows components try one activation path first and fall back to another. Microsoft advises against taking ownership from TrustedInstaller or changing the ACLs.

This post is for sysadmins, help desk operators, power users and any Windows user who opens Event Viewer to troubleshoot a problem. They find a pile of 10016 warnings that look alarming but rarely relate to the problem at hand, and reading past them costs time. Security teams sometimes ask whether the events point to lateral movement, which the message text does not answer either.

So what happens in practice? Because nobody wants to spend their afternoon cross-referencing GUIDs in `regedit` and `dcomcnfg`, most teams suppress Event ID 10016 globally in their SIEM or Event Viewer and move on.

## Why Blanket Suppression is a Bad Idea

Cutting noise is necessary, but muting an entire Event ID without checking what fires also hides real problems that share it:

- **Denied remote activation:** When a remote caller lacks Remote Launch or Remote Activation permission, Windows logs 10016 with the caller's address. The documented cases are failing management tools, such as a [DPM agent installation](https://learn.microsoft.com/en-us/answers/questions/1350519/mabs-dpm-error-296-cannot-install-agent-on-just-1), and these remote events are easy to miss among the local by-design ones.
- **Broken third-party apps and leftover callers:** A third-party service may be failing because its service account lacks Local Activation permission, or an uninstalled application may have left a scheduled task calling a dead CLSID.

For security teams, 10016 is not a source for detection or threat hunting. Public rules for DCOM lateral movement correlate inbound RPC traffic with the DCOM server process and its children, as Elastic's [MMC20 rule](https://elastic.github.io/detection-rules-explorer/rules/51ce96fb-9e52-4dad-b0ba-99b54440fc9a) and FalconForce's [Sentinel analytic](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/FalconFriday/Analytic%20Rules/DCOMLateralMovement.yaml) do. None of them uses 10016, which records only denied requests. The reason to triage 10016 is operational, and the security impact of suppressing the verified cases is low.

Just like tuning a baseline or a SIEM ruleset, you shouldn't ignore everything blindly: you check each case, verify whether it is safe, and suppress only what you can justify.

## Automating the Check with PSDcomTriage

I got tired of doing the registry and ACL lookups manually, so I put together a PowerShell module called [PSDcomTriage](https://github.com/zbalkan/PSDcomTriage) and published it to the [PowerShell Gallery](https://www.powershellgallery.com/packages/PSDcomTriage).

```powershell
Install-Module -Name PSDcomTriage -Scope CurrentUser
Import-Module -Name PSDcomTriage
```

The report and filter cmdlets never change registry keys or DCOM permissions. `Get-Dcom10016Report` reads the 10016 events from the local System log, groups duplicates into cases, and pulls context from the local machine:

- **COM, WinRT, and PackagedCOM lookups:** Checks 64/32-bit CLSID and AppID keys, `PackagedCom` (MSIX/AppX), and `WindowsRuntime\ActivatableClassId` / `Server` keys (which show up with class names like `Windows.SecurityCenter.WscBrokerManager` and `AppID = Unavailable`).
- **Binary and ownership verification:** Resolves `LocalService` (including `ServiceDll` behind `svchost.exe`), `LocalServer32`, `DllSurrogate`, and `InprocServer32`. It checks if the key is owned by TrustedInstaller and verifies the binary's Authenticode signature.
- **ACL comparison:** Decodes the binary `LaunchPermission` / `AccessPermission` (or `Ole\Default*Permission`) descriptor into COM rights and checks if the caller is currently allowed. It flags events as `AlreadyRemediated` when their permission has since been fixed.
- **User hives and AppContainers:** Checks loaded HKU hives for per-user CLSID overrides and resolves AppContainer SIDs to their display names.

## Running the Triage

Without any parameters, the report prints one row per case, with the number of events behind that case in the `Count` column:

```powershell
Get-Dcom10016Report
```

To list only the cases that are not safe to suppress, together with the rationale and the remediation for each:

```powershell
Get-Dcom10016Report -Days 30 |
    Where-Object RemediationType -ne 'Suppress' |
    Format-List
```

`Format-List *` shows every property described above, including the registration, signer, ACL and hive checks. On RDS or other multi-user hosts, add `-CollapseUsers` to merge ordinary user accounts into one case per component.

## Why Not Just Use Microsoft's XML Filter from KB4022522?

KB4022522 offers a static query for Event Viewer:

```xpath
(
  Data[@Name='param4'] and Data='{D63B10C5-BB46-4990-A94F-E40B9D520160}' and
  Data[@Name='param5'] and Data='{9CA88EE3-ACB7-47C8-AFC4-AB702511C276}' and
  Data[@Name='param8'] and Data='S-1-5-18'
)
```

The snippet has four problems:

1. **Event Viewer's XPath limit (~32 predicates):** Event Viewer rejects custom view queries beyond roughly 32 boolean predicates, a separate ceiling from Microsoft's documented [20-expression limit](https://learn.microsoft.com/en-us/windows/win32/wes/consuming-events) for plain XPath queries. Writing `Data[@Name='param4']` and `Data='{GUID}'` uses 6 predicates per rule. Once you add more than 5 components, Event Viewer throws "The specified query is invalid". Writing `Data[@Name='param4']='{GUID}'` binds the name and value in one step and cuts predicate usage in half (3 per case), so the bound form fits about ten cases.
2. **Loose matching:** `Data[@Name='param4']` and `Data='{GUID}'` only checks that param4 exists and some `<Data>` node equals `{GUID}`.
3. **Outdated list:** It only covers 4 hardcoded GUIDs and misses WinRT classes (`param5='Unavailable'`) and domain/local user SIDs.
4. **Missing param8 checks:** One of the clauses in KB4022522 leaves out `param8` (the caller SID), which suppresses that CLSID for everyone instead of just the expected account.

## Hiding All 10016 Events

If you only want the warnings out of the way, KB4022522 states that these events can be safely ignored because they are by design. The simplest option is then a custom view of the System log without any 10016 event, which you can create with the steps in the next section:

```xml
<QueryList>
  <Query Id="0" Path="System">
    <Select Path="System">*</Select>
    <Suppress Path="System">
      *[System[Provider[@Name='Microsoft-Windows-DistributedCOM'] and (EventID=10016)]]
    </Suppress>
  </Query>
</QueryList>
```

This view also hides the remote denials and broken third-party callers described earlier, so it suits a machine you troubleshoot now and then, whereas the verified filter below suits hosts you maintain.

## Creating a "Filtered DCOM 10016 Events" Custom View

Pipe the verified `Suppress` cases into `New-Dcom10016Filter` to build the query:

```powershell
Get-Dcom10016Report |
    Where-Object RemediationType -eq 'Suppress' |
    New-Dcom10016Filter |
    Set-Clipboard
```

Then open Event Viewer (`eventvwr.msc`), right-click *Custom Views -> Create Custom View...*, switch to the XML tab, check *Edit query manually*, and paste the query from your clipboard. In the example output below, the user SIDs are redacted, so it will not match anything if copied as-is:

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
        (Data[@Name='param2']='Local')
        and
        (
          (Data[@Name='param11']='Unavailable' and (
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
          ))
        )
      ]]
    </Suppress>
  </Query>
</QueryList>
```

{% include gallery id="galleryFilter" caption="The custom view's XML tab in Event Viewer, with *Edit query manually* checked and the generated query pasted" %}

Save it as Filtered DCOM 10016 Events. The `Select` block collects every 10016 event and the `Suppress` block hides the cases you verified as noise, so the view displays only the 10016 events that still need attention. If you would rather see the whole System log without the verified noise, as in Microsoft's query, replace the contents of the `Select` block with `*`. That blocklist errs on the side of visibility, because new or non-Windows cases stay in view until you verify them. If you are troubleshooting one component, an allowlist that selects only its cases gives a cleaner view, at the cost of hiding anything you did not anticipate. The query also matches the local permission wording and each case's AppContainer SID, so a remote request or another container with the same CLSID, APPID and SID stays in view. Events that Windows failed to render keep their data only as a raw payload under `ProcessingErrorData`. The query has no `EventData` to match there, so those events stay in view, although the report decodes them.

## Repairing a Blocked Third-Party Application

For the second case in the list above, version 1.4 adds a repair path. `New-Dcom10016RepairPlan` re-assesses each case against the registry and the System log, and only `ThirdPartyDenied` cases become eligible, with `MicrosoftProduct` cases allowed through `-IncludeVendorReview`. `WindowsByDesign` cases are always refused, because KB4022522 already names suppression as the right answer for them.

```powershell
$plans = Get-Dcom10016Report | New-Dcom10016RepairPlan
$plans | Where-Object Eligible | Repair-Dcom10016Permission -WhatIf
$results = $plans | Where-Object Eligible | Repair-Dcom10016Permission -Confirm -PassThru
$results | Where-Object Status -eq 'Applied' | Restore-Dcom10016Permission -Confirm
```

The repair grants the one denied local right to the one requester on the AppID's own `LaunchPermission` or `AccessPermission` value, leaving machine-wide defaults, restrictions, deny entries and registry ownership untouched. Before writing, it saves the original value as a rollback record under `%ProgramData%\PSDcomTriage\Backups` and refuses to continue if the value changed since planning. An `Applied` status confirms the written and verified descriptor, so run the failing workflow again and check for new 10016 events to confirm that the application itself works.

Run `Get-Dcom10016Report` on the next host where 10016 warnings get in the way of troubleshooting, and keep the filter it produces once you have checked its verdicts. The [source code](https://github.com/zbalkan/PSDcomTriage) and the [PowerShell Gallery package](https://www.powershellgallery.com/packages/PSDcomTriage) are both public, so you can review the classification logic before relying on its `Suppress` verdicts.
