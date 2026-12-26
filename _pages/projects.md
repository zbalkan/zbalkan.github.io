---
permalink: /projects/
title: "Projects"
redirect_from:
  - /foss/
---

I write and maintain open-source software for security engineering, infrastructure and systems administration. I also contribute to the projects I use, some of which my own tools depend on.

My projects are available on my [personal](https://github.com/zbalkan/) and [company](https://github.com/DeltaZulu-OU) GitHub accounts. For projects maintained by others, I list accepted contributions and leave out routine changes such as dependency updates.

## Selected upstream contributions

Some of my contributions are to software used widely across operating systems, development environments and network infrastructure.

- [systemd](https://github.com/systemd/systemd) — Improved DNSSEC validation diagnostics and error handling in systemd-resolved, addressing [an issue dating back to 2017](https://github.com/systemd/systemd/pull/45555). I also [wrote about the experience](/systemd/).
- [curl](https://github.com/curl/curl) — Co-authored a [thread pool shutdown fix](https://github.com/curl/curl/commit/e31d22f8650c2d7673f1db78aa1f404f8bdbd133) with regression tests to ensure idle and newly created workers terminate cleanly during shutdown. I also removed documentation for [two](https://github.com/curl/curl/pull/24582) [obsolete features](https://github.com/curl/curl/pull/24583), corrected examples for [forms](https://github.com/curl/curl/pull/24602), [IMAP](https://github.com/curl/curl/pull/24601), [HAProxy](https://github.com/curl/curl/pull/24624) and [IPFS](https://github.com/curl/curl/pull/24625), and clarified the documentation on [authentication](https://github.com/curl/curl/pull/24603), [IPv6](https://github.com/curl/curl/pull/24604) and [proxies](https://github.com/curl/curl/pull/24605).
- [Apache Maven Wrapper](https://github.com/apache/maven-wrapper) — [Replaced MD5 with SHA-256](https://github.com/apache/maven-wrapper/pull/157) to support Windows systems restricted to FIPS-approved cryptography.

Much of my other upstream work is related to Wazuh, Technitium DNS Server and the libraries I use in my own projects.

## Wazuh and detection engineering

I maintain a [toolkit for Wazuh 4.x](/wazuh-toolkit/) for developing, testing and reviewing detection rules. These tools grew out of problems I encountered while working with [Wazuh](https://wazuh.com/?utm_source=ambassadors&utm_medium=referral&utm_campaign=ambassadors+program).

- [wazuhdevenv](https://github.com/zbalkan/wazuhdevenv) sets up a local Wazuh manager for rule development and testing.
- [wazuhtester](https://github.com/zbalkan/wazuhtester) provides access to the Wazuh rule testing service from Python, the command line and pytest.
- [wazuhtestgen](https://github.com/zbalkan/wazuhtestgen) generates tests from existing test files, rule files and Windows event logs.
- [wazuh-rule-tests](https://github.com/zbalkan/wazuh-rule-tests) provides regression tests for built-in rules, released for specific Wazuh versions.
- [wazuhevtx](https://github.com/zbalkan/wazuhevtx) converts Windows event log files into the JSON format produced by a Wazuh agent.
- [wazuhregex](https://github.com/zbalkan/wazuhregex) tests patterns against all three regular expression engines used in Wazuh rules.
- [rulevis](https://github.com/zbalkan/rulevis) visualises relationships between rules to help identify loops, duplicates and redundant rules.
- [wazuhcoverage](https://github.com/zbalkan/wazuhcoverage) analyses archived events to identify gaps in rule coverage.
- [wresult](https://github.com/zbalkan/wresult) shows the effective agent configuration after its configuration files are merged.
- [wazuhscatune](https://github.com/zbalkan/wazuhscatune) helps tailor hardening baselines and document exceptions.

I also contribute to Wazuh itself:

- [Wazuh](https://github.com/wazuh/wazuh) — Fixed a character check that caused file integrity monitoring to skip filenames containing certain non-ASCII characters, in both the [main repository](https://github.com/wazuh/wazuh/pull/26289) and the [separate agent](https://github.com/wazuh/wazuh-agent/pull/180). I also improved a [registry monitoring warning](https://github.com/wazuh/wazuh/pull/20423).
- [wazuh-packages](https://github.com/wazuh/wazuh-packages) — Fixed installation rollback behaviour that could [remove a working indexer](https://github.com/wazuh/wazuh-packages/pull/1775) or [leave services behind](https://github.com/wazuh/wazuh-packages/pull/1824).
- [Wazuh integrations](https://github.com/wazuh/integrations) — Updated the [Technitium DNS Server integration guide](https://github.com/wazuh/integrations/pull/114) to cover both versions of my log exporter.
- [Wazuh documentation](https://github.com/wazuh/wazuh-documentation) — Corrected a [broken test file reference](https://github.com/wazuh/wazuh-documentation/pull/5499).

## DNS

I use [Technitium DNS Server](https://technitium.com/dns/) as a [source of security telemetry](/technitium/) and for blocking malicious domains. Two applications I originally developed for the server are now [maintained separately](/technitium-apps/).

- [LogForwarderApp](https://github.com/DeltaZulu-OU/LogForwarderApp) enriches DNS query logs and forwards them to files, HTTP endpoints, syslog servers or ClickHouse. It grew out of the [Log Exporter app](https://github.com/TechnitiumSoftware/DnsServer/pull/1056) I wrote for Technitium.
- [MispConnectorApp](https://github.com/DeltaZulu-OU/MispConnectorApp) blocks malicious domains listed in MISP. It was [included in Technitium](https://github.com/TechnitiumSoftware/DnsServer/pull/1403) until version 15.0.

My upstream contributions include:

- [Technitium DNS Server](https://github.com/TechnitiumSoftware/DnsServer) — Added [logging of query blocking reasons](https://github.com/TechnitiumSoftware/DnsServer/pull/1421), corrected [syslog formatting](https://github.com/TechnitiumSoftware/DnsServer/pull/2190) and [error logging](https://github.com/TechnitiumSoftware/DnsServer/pull/2142), and documented the [default applications](https://github.com/TechnitiumSoftware/DnsServer/pull/1704).
- [TechnitiumLibrary](https://github.com/TechnitiumSoftware/TechnitiumLibrary) — Improved [DNS record validation](https://github.com/TechnitiumSoftware/TechnitiumLibrary/pull/72), [failure caching](https://github.com/TechnitiumSoftware/TechnitiumLibrary/pull/66) and signed message handling ([1](https://github.com/TechnitiumSoftware/TechnitiumLibrary/pull/65), [2](https://github.com/TechnitiumSoftware/TechnitiumLibrary/pull/67)). I also corrected checks in the [proxy](https://github.com/TechnitiumSoftware/TechnitiumLibrary/pull/48) and [one-time password](https://github.com/TechnitiumSoftware/TechnitiumLibrary/pull/54) implementations.

## Windows administration

These tools come from my work in Windows systems administration.

- [AppLister](https://github.com/zbalkan/AppLister) inventories installed software through WMI without relying on `Win32_Product`. Its discovery engine is derived from Bulk Crap Uninstaller.
- [slmgr-ps](https://github.com/zbalkan/slmgr-ps) is a PowerShell replacement for the Windows licence management script.
- [eolchecker](https://github.com/zbalkan/eolchecker) collects and queries software and hardware end-of-life dates.
- [PSDcomTriage](https://github.com/zbalkan/PSDcomTriage) analyses DCOM permission errors (Event ID 10016) and distinguishes expected Windows behaviour from permission issues worth investigating.
- [NetBannerNG](https://github.com/zbalkan/NetBannerNG) displays classification banners on Windows computers through Group Policy. It is still in development and uses H.Pipes for interprocess communication.

I have also contributed to the following projects:

- [Bulk Crap Uninstaller](https://github.com/BCUninstaller/Bulk-Crap-Uninstaller) — Added [command-line software inventory](https://github.com/BCUninstaller/Bulk-Crap-Uninstaller/pull/369), removed unwanted [console output from its library](https://github.com/BCUninstaller/Bulk-Crap-Uninstaller/pull/354), corrected an [uninstallation confirmation issue](https://github.com/BCUninstaller/Bulk-Crap-Uninstaller/pull/987), and improved its [installer](https://github.com/BCUninstaller/Bulk-Crap-Uninstaller/pull/986), [build](https://github.com/BCUninstaller/Bulk-Crap-Uninstaller/pull/988) and [tests](https://github.com/BCUninstaller/Bulk-Crap-Uninstaller/pull/985).
- [ADReplStatus](https://github.com/ryanries/ADReplStatus) — Introduced [parallel domain controller checks and timeouts](https://github.com/ryanries/ADReplStatus/pull/26), released in version 1.4.
- [LAPS4LINUX](https://github.com/schorschii/LAPS4LINUX) — Fixed an [error dialog](https://github.com/schorschii/LAPS4LINUX/pull/66).
- [Microsoft documentation](https://github.com/MicrosoftDocs/win32) — Corrected documentation on [Windows Server features](https://github.com/MicrosoftDocs/win32/pull/1643), [registry access](https://github.com/MicrosoftDocs/win32/pull/1862), [event log locations](https://github.com/MicrosoftDocs/SupportArticles-docs/pull/652) and [.NET task cancellation](https://github.com/dotnet/docs/pull/27453), and added [PowerShell examples](https://github.com/MicrosoftDocs/win32/pull/1644).

## Security tools

Some of these projects come from my work in payment security and security monitoring.

- [PANhunt](https://github.com/zbalkan/PANhunt) searches files, archives and mailboxes for payment card numbers. It extends the [original project by Dionach](https://github.com/dionach/PANhunt) with support for additional file formats.
- [fluent-plugin-pan-sanitizer](https://github.com/zbalkan/fluent-plugin-pan-sanitizer) masks payment card numbers in Fluentd logs using patterns derived from PANhunt. It is based on [a plugin by Kanmu](https://github.com/kanmu/fluent-plugin-pan-anonymizer).
- [ClipboardMonitor](https://github.com/zbalkan/ClipboardMonitor) detects payment card numbers copied to the Windows clipboard.
- [WinFIMLog](https://github.com/zbalkan/WinFIMLog) monitors Windows directories and registry keys for changes.
- [scan_browser_extensions](https://github.com/zbalkan/scan_browser_extensions) is a proof of concept for inventorying Firefox, Chrome and Edge extensions.
- [vmwarelog](https://github.com/zbalkan/vmwarelog) retrieves VMware logs by time and event type.

My contributions to other security projects include:

- [CrowdSec](https://github.com/crowdsecurity/crowdsec) — Improved [Windows firewall log collection](https://github.com/crowdsecurity/crowdsec/pull/2671) and documented [plugin paths](https://github.com/crowdsecurity/crowdsec-docs/pull/297). My earlier [file notification plugin](https://github.com/zbalkan/notification-file) has been superseded by an official implementation, which I use in my [Wazuh integration guide](/crowdsec-wazuh-integration/).
- [Lynis](https://github.com/CISOfy/lynis) — Added recognition of Wazuh for [malware detection](https://github.com/CISOfy/lynis/pull/1317) and [remote logging](https://github.com/CISOfy/lynis/pull/1318).
- [gene-rs](https://github.com/kunai-project/gene-rs) — Reduced repeated work in the Kunai rule engine by improving [rule lookups](https://github.com/kunai-project/gene-rs/pull/26) and [rule evaluation](https://github.com/kunai-project/gene-rs/pull/30).
- [wtfis](https://github.com/pirxthepilot/wtfis) — Added [AbuseIPDB support](https://github.com/pirxthepilot/wtfis/pull/70).
- [sysmon-modular](https://github.com/olafhartong/sysmon-modular) — Documented a method for [limiting the file archive size](https://github.com/olafhartong/sysmon-modular/pull/174).

## Libraries and developer tools

I contribute to libraries I use in my own software and occasionally work on performance and correctness problems in other projects.

- [NonBlocking](https://github.com/VSadov/NonBlocking) — Fixed concurrency issues in [clean-up](https://github.com/VSadov/NonBlocking/pull/28) and [enumeration](https://github.com/VSadov/NonBlocking/pull/32), and improved [hash distribution for large numeric keys](https://github.com/VSadov/NonBlocking/pull/36).
- [RE#](https://github.com/ieviev/resharp-dotnet) — Replaced a character-by-character scan with a [faster .NET search operation](https://github.com/ieviev/resharp-dotnet/pull/3), particularly useful when the next match is far away.
- [LiteDB](https://github.com/litedb-org/LiteDB) — Added [.NET 10 support and corrected test deadlocks](https://github.com/litedb-org/LiteDB/pull/2771).
- [Redash](https://github.com/getredash/redash) — Added [DuckDB support](https://github.com/getredash/redash/pull/7548), which I [wrote about here](/duckdb-redash-integration/).
- [H.Pipes](https://github.com/HavenDV/H.Pipes) — Added [encryption](https://github.com/HavenDV/H.Pipes/pull/11) and a [compact message format](https://github.com/HavenDV/H.Pipes/pull/10) for .NET named pipe communication.

## Forks and successors

When a useful project is no longer maintained or no longer meets my needs, I sometimes maintain a fork or write a successor.

- [AlternateStreamOverlay](https://github.com/zbalkan/AlternateStreamOverlay) displays NTFS alternate data streams in Windows Explorer. It continues [Lee Benfield's extension](https://www.benf.org/other/alternatestreamoverlay/index.html). My earlier [PSADS](https://github.com/zbalkan/PSADS) module manages these streams through PowerShell.
- [ditjson](https://github.com/zbalkan/ditjson) exports data from offline Active Directory databases as JSON, continuing BSI's [dumpntds](https://github.com/bsi-group/dumpntds).
- [RDPKeepAlive](https://github.com/zbalkan/RDPKeepAlive) keeps idle remote desktop sessions open without changing the order of open windows. It is based on [ImAlive](https://github.com/ryanries/ImAlive).
- [DZMAC](https://github.com/DeltaZulu-OU/dzmac) changes and restores MAC addresses. I wrote it as a successor to [Technitium MAC Address Changer](https://technitium.com/tmac/).
- [dznetcut](https://github.com/DeltaZulu-OU/dznetcut) is a local network discovery and ARP testing tool based on [CSArp-Netcut](https://github.com/globalpolicy/CSArp-Netcut).

## Earlier work

Some of my older projects are archived but remain available, including [PolParser](https://github.com/zbalkan/PolParser), a library for reading Group Policy `Registry.pol` files, and [yamldocs](https://github.com/zbalkan/yamldocs), a documentation generator for YAML files.
