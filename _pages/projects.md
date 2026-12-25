---
permalink: /projects/
title: "Projects"
redirect_from:
  - /foss/
---

I build small tools, mostly to remove friction from my own work, and I contribute to the open-source projects that those tools and my daily work depend on. The two are often connected, so this page lists them together by topic. My own projects live under my [personal](https://github.com/zbalkan/) and [company](https://github.com/DeltaZulu-OU) accounts on GitHub. For projects maintained by others, I list only changes that were accepted, and I leave out routine ones such as version updates.

## Wazuh and detection engineering

I maintain a [toolkit for Wazuh 4.x](https://zaferbalkan.com/wazuh-toolkit/) that covers writing, testing and reviewing detection rules. Each tool began as an answer to a gap I met while working with [Wazuh](https://wazuh.com/?utm_source=ambassadors&utm_medium=referral&utm_campaign=ambassadors+program), and they now build on each other.

- [wazuhdevenv](https://github.com/zbalkan/wazuhdevenv) sets up a local Wazuh manager, so that custom rules can be tested before they reach production.
- [wazuhtester](https://github.com/zbalkan/wazuhtester) sends logs to the Wazuh test service from Python, the command line or pytest. The other testing tools rely on it.
- [wazuhtestgen](https://github.com/zbalkan/wazuhtestgen) generates rule tests from Wazuh's own test files, rule files or Windows event logs.
- [wazuh-rule-tests](https://github.com/zbalkan/wazuh-rule-tests) is a set of regression tests for the built-in rules, released for specific Wazuh versions.
- [wazuhevtx](https://github.com/zbalkan/wazuhevtx) converts Windows event log files into the JSON format that a Wazuh agent produces.
- [wazuhregex](https://github.com/zbalkan/wazuhregex) checks a pattern against all three regular expression engines used in Wazuh rules.
- [rulevis](https://github.com/zbalkan/rulevis) draws the ruleset as an interactive graph, which helps to find loops, duplicates and redundant rules.
- [wazuhcoverage](https://github.com/zbalkan/wazuhcoverage) reads archived events and reports which ones the rules matched and which ones they missed.
- [wresult](https://github.com/zbalkan/wresult) shows the configuration an agent actually runs after all of its files are merged.
- [wazuhscatune](https://github.com/zbalkan/wazuhscatune) tailors a hardening baseline and records the reason for every exception.

In Wazuh itself, I have worked on the agent, the installer and the documentation:

- [Wazuh](https://github.com/wazuh/wazuh/pull/26289) and its [separate agent](https://github.com/wazuh/wazuh-agent/pull/180) skipped files whose names contained letters such as Ü, Ş or Ç during integrity monitoring. I corrected the character check behind it. I also made [a registry warning](https://github.com/wazuh/wazuh/pull/20423) name the key it refers to, which the Wazuh team extended and merged.
- [wazuh-packages](https://github.com/wazuh/wazuh-packages) holds the installation script, which I stopped from [removing a working indexer](https://github.com/wazuh/wazuh-packages/pull/1775) when only the cluster start-up had failed, and fixed [services left behind](https://github.com/wazuh/wazuh-packages/pull/1824) after a rollback.
- [Wazuh integrations](https://github.com/wazuh/integrations/pull/114) includes a guide for Technitium DNS Server, which I expanded to cover both versions of my log exporter. I also repaired [a broken test file link](https://github.com/wazuh/wazuh-documentation/pull/5499) in the main documentation.

## DNS

Most of my DNS work is around [Technitium DNS Server](https://technitium.com/dns/), which I use as [a source of security telemetry](https://zaferbalkan.com/technitium/) and a place to block malicious domains. Two of my projects began as apps inside it and [later moved out](https://zaferbalkan.com/technitium-apps/).

- [LogForwarderApp](https://github.com/DeltaZulu-OU/LogForwarderApp) enriches DNS query logs and sends them to files, HTTP endpoints, syslog servers or ClickHouse. It grew out of the [Log Exporter app](https://github.com/TechnitiumSoftware/DnsServer/pull/1056) that I wrote for Technitium, which its maintainer still ships.
- [MispConnectorApp](https://github.com/DeltaZulu-OU/MispConnectorApp) blocks malicious domains listed in a MISP threat intelligence server. It was [part of Technitium](https://github.com/TechnitiumSoftware/DnsServer/pull/1403) until version 15.0, and I maintain it separately now.

I continue to contribute to the server and to the software around it:

- [Technitium DNS Server](https://github.com/TechnitiumSoftware/DnsServer) logs can now [show why a query was blocked](https://github.com/TechnitiumSoftware/DnsServer/pull/1421). I also fixed the [syslog format](https://github.com/TechnitiumSoftware/DnsServer/pull/2190) and [error logging](https://github.com/TechnitiumSoftware/DnsServer/pull/2142), and wrote the [README files](https://github.com/TechnitiumSoftware/DnsServer/pull/1704) for its default apps.
- [TechnitiumLibrary](https://github.com/TechnitiumSoftware/TechnitiumLibrary) is the networking code underneath the server. I made it [reject malformed records](https://github.com/TechnitiumSoftware/TechnitiumLibrary/pull/72), [limit how long failures are cached](https://github.com/TechnitiumSoftware/TechnitiumLibrary/pull/66), and handle signed messages more safely in [two](https://github.com/TechnitiumSoftware/TechnitiumLibrary/pull/65) [places](https://github.com/TechnitiumSoftware/TechnitiumLibrary/pull/67). I also fixed two faulty checks, in the [proxy](https://github.com/TechnitiumSoftware/TechnitiumLibrary/pull/48) and [one-time password](https://github.com/TechnitiumSoftware/TechnitiumLibrary/pull/54) code.
- [systemd-resolved](https://github.com/systemd/systemd/pull/45555) rejected some DNSSEC answers without giving a reason, in an issue that had been open since 2017. I added the explanation, corrected the error handling around it, and [wrote about the experience](https://zaferbalkan.com/systemd/).

## Windows administration

Many of my tools come from years of managing Windows systems, where a small utility can replace a slow or awkward built-in one.

- [AppLister](https://github.com/zbalkan/AppLister) keeps an inventory of installed software and publishes it through WMI, as an alternative to the problematic `Win32_Product` class. Its discovery engine is a reduced version of the one in Bulk Crap Uninstaller, listed below.
- [slmgr-ps](https://github.com/zbalkan/slmgr-ps) is a PowerShell replacement for the `slmgr` script that manages Windows licences.
- [eolchecker](https://github.com/zbalkan/eolchecker) collects end-of-life dates for software and hardware, and lets you query them locally.
- [PSDcomTriage](https://github.com/zbalkan/PSDcomTriage) sorts through DCOM permission errors, recorded in Windows as Event ID 10016. It separates harmless noise from the few events worth investigating, and can repair a blocked third-party application.
- [NetBannerNG](https://github.com/zbalkan/NetBannerNG) displays a classification banner on managed Windows computers, configured through Group Policy. It is still in development, and its parts communicate through H.Pipes, a library I have also contributed to.

I have also contributed to these projects:

- [Bulk Crap Uninstaller](https://github.com/BCUninstaller/Bulk-Crap-Uninstaller) provides the engine behind AppLister. I added [a command that lists installed applications](https://github.com/BCUninstaller/Bulk-Crap-Uninstaller/pull/369) and [kept its library from writing to the console](https://github.com/BCUninstaller/Bulk-Crap-Uninstaller/pull/354). Later I fixed a case where [the confirmed entry and the executed one could differ](https://github.com/BCUninstaller/Bulk-Crap-Uninstaller/pull/987), and improved its [installer](https://github.com/BCUninstaller/Bulk-Crap-Uninstaller/pull/986), [build](https://github.com/BCUninstaller/Bulk-Crap-Uninstaller/pull/988) and [tests](https://github.com/BCUninstaller/Bulk-Crap-Uninstaller/pull/985).
- [ADReplStatus](https://github.com/ryanries/ADReplStatus/pull/26) shows whether Active Directory domain controllers replicate correctly. My changes became version 1.4, which checks controllers in parallel and no longer waits indefinitely for unreachable ones.
- [LAPS4LINUX](https://github.com/schorschii/LAPS4LINUX/pull/66) manages Windows local administrator passwords from Linux and macOS, and I fixed its error dialog.
- [Microsoft's documentation](https://github.com/MicrosoftDocs/win32) had several errors that I corrected, covering [server features](https://github.com/MicrosoftDocs/win32/pull/1643), [registry access](https://github.com/MicrosoftDocs/win32/pull/1862), [event log locations](https://github.com/MicrosoftDocs/SupportArticles-docs/pull/652) and [cancelling tasks in .NET](https://github.com/dotnet/docs/pull/27453). I added PowerShell examples to [some of the pages](https://github.com/MicrosoftDocs/win32/pull/1644).

## Older software I keep alive

Small utilities can stay useful long after their authors have moved on. When I still need one, I maintain a fork or write a successor, and I keep the credit with the original authors.

- [PANhunt](https://github.com/zbalkan/PANhunt) searches files, archives and mailboxes for payment card numbers. It continues the [original project by Dionach](https://github.com/dionach/PANhunt) and supports many more file types.
- [fluent-plugin-pan-sanitizer](https://github.com/zbalkan/fluent-plugin-pan-sanitizer) masks card numbers in logs that pass through Fluentd. It is a fork of a [plugin by Kanmu](https://github.com/kanmu/fluent-plugin-pan-anonymizer), with detection patterns derived from PANhunt.
- [AlternateStreamOverlay](https://github.com/zbalkan/AlternateStreamOverlay) shows hidden NTFS data streams in Windows Explorer, including the mark left on downloaded files. I maintain it as a fork of [Lee Benfield's extension](https://www.benf.org/other/alternatestreamoverlay/index.html), and my older [PSADS](https://github.com/zbalkan/PSADS) module manages the same streams from PowerShell.
- [ditjson](https://github.com/zbalkan/ditjson) extracts Active Directory data from an offline database as JSON, continuing the work of [dumpntds](https://github.com/bsi-group/dumpntds) by BSI.
- [RDPKeepAlive](https://github.com/zbalkan/RDPKeepAlive) keeps idle remote desktop sessions open. It is based on [ImAlive](https://github.com/ryanries/ImAlive), and leaves the order of open windows unchanged.
- [DZMAC](https://github.com/DeltaZulu-OU/dzmac) changes and restores MAC addresses. I wrote it as a successor to [Technitium MAC Address Changer](https://technitium.com/tmac/), a tool I had used for years.
- [dznetcut](https://github.com/DeltaZulu-OU/dznetcut) discovers hosts on a local network and runs authorised ARP disruption tests. It started as a fork of [CSArp-Netcut](https://github.com/globalpolicy/CSArp-Netcut).

## Security tools

Most of these tools are small and serve one purpose each. ClipboardMonitor complements PANhunt, which is listed above.

- [ClipboardMonitor](https://github.com/zbalkan/ClipboardMonitor) runs in the background on Windows and detects card numbers copied to the clipboard.
- [WinFIMLog](https://github.com/zbalkan/WinFIMLog) is a Windows service that monitors critical directories and registry keys for changes.
- [scan_browser_extensions](https://github.com/zbalkan/scan_browser_extensions) is a proof of concept that lists the extensions installed in Firefox, Chrome and Edge.
- [vmwarelog](https://github.com/zbalkan/vmwarelog) pulls VMware logs by time and type, which avoids the noise of collecting everything over syslog.

I have contributed to other security projects as well:

- [CrowdSec](https://github.com/crowdsecurity/crowdsec/pull/2671) blocks attackers based on what it finds in logs. I made its default Windows setup read every firewall log instead of a single file, and [added a note about plugin paths to its documentation](https://github.com/crowdsecurity/crowdsec-docs/pull/297). My early [file notification plugin](https://github.com/zbalkan/notification-file) has since been superseded by an official one, which my guide to [connecting CrowdSec and Wazuh](https://zaferbalkan.com/crowdsec-wazuh-integration/) uses.
- [Lynis](https://github.com/CISOfy/lynis) audits the security of Linux and Unix systems. I added checks that recognise Wazuh as [a malware scanner](https://github.com/CISOfy/lynis/pull/1317) and as [a remote logging tool](https://github.com/CISOfy/lynis/pull/1318).
- [gene-rs](https://github.com/kunai-project/gene-rs) is the rule engine of the Kunai security monitoring project for Linux. I reduced the work it repeats for every event, first in [rule lookups](https://github.com/kunai-project/gene-rs/pull/26) and then in [rule evaluation](https://github.com/kunai-project/gene-rs/pull/30).
- [wtfis](https://github.com/pirxthepilot/wtfis/pull/70) looks up domains and IP addresses for analysts, and I added AbuseIPDB as one of its sources.
- [sysmon-modular](https://github.com/olafhartong/sysmon-modular/pull/174) is a modular Sysmon configuration, and I added a link to a method for limiting the size of its file archive.

## Libraries and developer tools

Other people maintain all of the projects in this section, and most of them are for .NET developers. My changes to NonBlocking and RE# came out of research into data structures and algorithms, which I used to look for small improvements in existing code.

- [curl](https://github.com/curl/curl) had documentation that no longer matched its behaviour. I removed instructions for [two](https://github.com/curl/curl/pull/24582) [dropped features](https://github.com/curl/curl/pull/24583) and repaired examples for [forms](https://github.com/curl/curl/pull/24602), [IMAP](https://github.com/curl/curl/pull/24601), [HAProxy](https://github.com/curl/curl/pull/24624) and [IPFS](https://github.com/curl/curl/pull/24625). I also clarified the text on [authentication](https://github.com/curl/curl/pull/24603), [IPv6](https://github.com/curl/curl/pull/24604) and [proxies](https://github.com/curl/curl/pull/24605). I also co-authored [a thread pool shutdown fix](https://github.com/curl/curl/commit/e31d22f8650c2d7673f1db78aa1f404f8bdbd133) that waits for idle and newly created workers to exit, preventing their memory from being reported as lost when curl exits quickly.
- [Redash](https://github.com/getredash/redash/pull/7548) builds dashboards from database queries, and I added support for DuckDB. I described it at the time as [a piece of glue](https://zaferbalkan.com/duckdb-redash-integration/) between two projects I like.
- [H.Pipes](https://github.com/HavenDV/H.Pipes) lets .NET programs exchange messages through named pipes. I added [encryption](https://github.com/HavenDV/H.Pipes/pull/11) and [a compact message format](https://github.com/HavenDV/H.Pipes/pull/10), and I use the library in NetBannerNG.
- [NonBlocking](https://github.com/VSadov/NonBlocking) is a .NET dictionary for programs with many threads. I fixed two rare timing bugs, in [clean-up](https://github.com/VSadov/NonBlocking/pull/28) and [enumeration](https://github.com/VSadov/NonBlocking/pull/32), and improved [how large numeric keys are distributed](https://github.com/VSadov/NonBlocking/pull/36).
- [RE#](https://github.com/ieviev/resharp-dotnet/pull/3) is a regular expression engine for .NET. I replaced one of its character-by-character scans with a faster search built into .NET, which helps most when the next match is far away.
- [LiteDB](https://github.com/litedb-org/LiteDB/pull/2771) is a small database for .NET that uses a single file. I added .NET 10 support and fixed tests that could deadlock.
- [Maven Wrapper](https://github.com/apache/maven-wrapper/pull/157) failed on Windows machines restricted to FIPS-approved cryptography. I replaced MD5 with SHA-256 so that it works there.

## Earlier work

Some of my older projects are archived but still available. [PolParser](https://github.com/zbalkan/PolParser) is a library for reading Group Policy `Registry.pol` files, and [yamldocs](https://github.com/zbalkan/yamldocs) generates documentation from YAML files.
