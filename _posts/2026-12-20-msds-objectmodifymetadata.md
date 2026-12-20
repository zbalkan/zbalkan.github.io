---
title: "A one-line comment that became an Active Directory attribute"
excerpt: "A comment under a Microsoft Technical Takeoff session led to msDS-ObjectModifyMetaData, a constructed attribute that records who last changed each attribute of an Active Directory object."
tags:
  - Active Directory
  - Windows Server
  - Digital forensics
  - Community Contribution
galleryReply:
  - url: /assets/images/omm-tech-community-reply.png
    image_path: /assets/images/omm-tech-community-reply.png
gallerySchema:
  - url: /assets/images/omm-schema.png
    image_path: /assets/images/omm-schema.png
---

These are experimental observations from a single-DC lab on Windows Server 2028 Insider Preview builds 29683 and 29706 (schema version 93). The attribute is undocumented and planned for Windows Server 2028, so its behaviour may change before release.
{: .notice--info}

When a critical account is disabled, a service principal name is altered, or an unexpected permission appears in Active Directory, every administrator reaches for replication metadata first. It tells you the exact second the attribute changed, the version number, and the domain controller that accepted the write -everything except the one thing you actually need to know: who made the change. That answer lived in event Security/5136, and only if the audit policy (`DS Access`/`Audit Directory Service Changes`) and SACLs were already in place and the events were still retained when you went looking. In Windows Server Insider Preview, the object finally carries part of that answer itself, because a new constructed attribute, `msDS-ObjectModifyMetaData`, records who last modified each of its attributes. How complete that record is depends on the write path, on the DC you ask and on whether the attribute is linked.

The attribute has a personal history for me. In November 2023 Linda Taylor and Wayne McIntyre presented [What's new in Active Directory](https://techcommunity.microsoft.com/event/WindowsEvents/whats-new-in-active-directory/3971596) at Microsoft Technical Takeoff. Both work in the Active Directory team at Microsoft, Linda as a Principal Software Engineer and Wayne as a Software Engineer. Under the session I commented that "AD desperately needs creatorsName and modifiersName attributes". [X.501](https://www.itu.int/rec/T-REC-X.501-201910-I) defines both, and [RFC 4512](https://www.rfc-editor.org/rfc/rfc4512#section-3.4) states that "servers SHOULD maintain the 'creatorsName', 'createTimestamp', 'modifiersName', and 'modifyTimestamp' attributes for all entries of the DIT." In spring 2026 Wayne told me the new attribute had come from that comment, and in September he told me to brag away.
I am grateful to Linda, to Wayne and to the Active Directory team for picking the comment up, and to the developers on that team who wrote the code. I had been meaning to write about it since the spring, but procrastinated for over half a year before finally pushing to publish before the end of the year. Besides bragging, I wanted to say thank you properly by testing the attribute, so in a single-DC lab I made one controlled write at a time and recorded the attribute before and after each one.

I am grateful to Linda, to Wayne and to the Active Directory team for picking the comment up. Credit also goes to the developers on that team who wrote the code for the feature. Besides bragging, I wanted to say thank you by testing the attribute. In a single-DC lab I made one controlled write at a time and recorded the attribute before and after each one.

{% include gallery id="galleryReply" caption="The Tech Community reply confirming that the comment led to the feature request and that the attribute is planned for Windows Server 2028." %}

## Each object shows who changed its attributes

The base schema defines `msDS-ObjectModifyMetaData` as a constructed attribute. Its `adminDescription` states the design: "A construct attribute that return the metadata that contains the SID or DSA GUID to trace of the last modification of each attributes on the object in readable format."

{% include gallery id="gallerySchema" caption="The schema definition in ADSIEdit: constructed and part of the base schema (`systemFlags` 20, that is 0x4 plus 0x10, `attributeID` 1.2.840.113556.1.4.2380), single-valued, Unicode string syntax (`attributeSyntax` 2.5.5.12, `oMSyntax` 64), with the administrative description quoted above." %}

The DC computes the value on each read from the underlying binary `objectModifyMetaData` attribute and returns one entry per attribute, in the form `attribute: identity`. The identity is either the SID of a security principal or the GUID of a DC's NTDS Settings object, its directory service agent (DSA):

```text
objectCategory: S-1-5-21-87723817-3182358479-2544823439-500
lastLogonTimestamp: {43E16E1C-65D3-4392-9EBD-401EDF900151}
```

A few lines of PowerShell turn those values into an answer you can read:

```powershell
$dn = 'CN=omm-t1,OU=OMM-Test,DC=corp,DC=internal'
$s  = [adsisearcher]"(distinguishedName=$dn)"
$null = $s.PropertiesToLoad.Add('msDS-ObjectModifyMetaData')

$r = $s.FindOne()
if (-not $r) { throw "Object not found: $dn" }

foreach ($v in $r.Properties['msds-objectmodifymetadata']) {
    $attr, $id = $v -split ': ', 2
    $who = if ($id -like 'S-1-*') {
        try { ([System.Security.Principal.SecurityIdentifier]$id).Translate([System.Security.Principal.NTAccount]).Value }
        catch { $id }
    } else { "DC (DSA $id)" }
    [pscustomobject]@{ Attribute = $attr; ModifiedBy = $who }
}
```

After a delegated administrator changed the `description` of a user that Administrator had created, the abridged output looked like this:

```text
Attribute          ModifiedBy
---------          ----------
description        CORP\omm-p2
userAccountControl CORP\Administrator
whenCreated        CORP\Administrator
objectClass        CORP\Administrator
```

The output therefore shows the creator on creation-time attributes such as `whenCreated` and `objectClass`, and the last modifier on the rest. In Active Directory that granularity is worth more than a single `modifiersName` per object. The DC rewrites attributes such as `lastLogonTimestamp` on its own, so an object-level modifier would mostly name the system.

Read the attribute with `[adsisearcher]`, raw LDAP or [AdFind](https://www.joeware.net/freetools/tools/adfind/usage.htm), which decodes the DSA GUID as `[ODSA]Site\DC`. Over LDAP, the DC returns all 7 to 40 entries I saw on each object, ordered by attribute ID (`ATTRTYP`) rather than by time. Because the schema declares `isSingleValued` as `TRUE`, `Get-ADObject` and `Get-ADUser` collapse that list to a single entry, which can look as if the attribute is pointing at the wrong attribute or principal if you do not read the full LDAP response. A search filter such as `(msDS-ObjectModifyMetaData=*)` fails, so you query it one object at a time. With a single DC, I could not test replication, but Wayne confirmed after reading a draft that only the DC where a write originates records the SID. Other DCs receive the change through replication and record the DSA GUID of that originating DC instead.

## Attribution follows the write path

For changes made over LDAP, the attribute named the writer's SID on exactly the attributes touched, whether the writer was Administrator or a plain user with delegated rights. That covered creating users, groups and OUs, modifying and clearing values, renames, moves, `gPLink`, unlocking and password resets with `Set-ADAccountPassword`. Comparing the attribute against `Get-ADReplicationAttributeMetadata` and `uSNChanged` confirms that the last writer wins per attribute: alternating writes between `Administrator` and `omm-p2` incremented each changed attribute's replication version (`1 → 2 → 3 → 4`) and replaced the recorded SID each time. Supplying an identical value left both the replication version and `uSNChanged` unchanged, and clearing a value incremented the version while keeping the entry naming whoever cleared it. A multi-valued attribute such as `servicePrincipalName` names whoever last added or removed any of its values, and an ACL change is attributed to `nTSecurityDescriptor` as a whole.

Other paths left the DSA GUID in place of a SID, even when the same principals made the changes:

| Write path | Recorded identity |
| --- | --- |
| LDAP: the ActiveDirectory module, the ADSI LDAP provider that Active Directory Users and Computers (ADUC) uses to enable and disable accounts, the Group Policy API | The writer's SID |
| Password set over LDAP (`New-ADUser`, `Set-ADAccountPassword`) | The writer's SID, including on `unicodePwd` |
| Password reset through ADSI `SetPassword`, the ADUC path, on a DC without LDAPS | DSA |
| SAMR: `net user`, the WinNT provider, `NetUserChangePassword` | DSA, on each attribute the call rewrote |
| The DC's own writes: promotion, logon, lockout | DSA |
| A change replicated in from another DC (per Wayne, not tested here) | DSA of the originating DC |
| Linked attributes such as group membership (`member`) | Nothing |

The DSA cases share one pattern: the change reached the directory through a path that did not carry the caller's identity into the attribute. A single SAMR call by the delegated user rewrote eleven user attributes and replaced their attribution with the DSA. One of them was a `description` the same user had set over LDAP minutes earlier. Testing the same `description` attribute under `Administrator` across `Set-ADUser` (LDAP), `net user /domain /comment` (SAMR) and a second `Set-ADUser` (LDAP) shifted the recorded identity from Administrator SID → DSA GUID → Administrator SID across replication versions `2 → 3 → 4`, confirming that a later LDAP write restores SID attribution after a SAMR overwrite. The ADUC password reset is the case most administrators will meet: [`IADsUser::SetPassword`](https://learn.microsoft.com/en-us/windows/win32/api/iads/nf-iads-iadsuser-setpassword) writes the password over LDAP only when it has an SSL channel, and otherwise falls back to Kerberos and then to `NetUserSetInfo`, which travels over SAMR. My lab DC had no LDAPS, so the reset took one of the two fallbacks and recorded the DSA, though I did not capture which one and have not tested the same reset with LDAPS in place. A DSA GUID therefore names the DC itself, a caller the attribute did not capture, or the DC where a replicated change originated. A SID names the last principal to write that attribute over LDAP, and only the originating DC holds it.

## Group membership stays with the event logs

Adding and removing members, by Administrator or by the delegated user, produced no `member` entry at all, and only the per-value replication metadata in `msDS-ReplValueMetaData` changed. Comparing the attribute with replication metadata across the test objects showed the same boundary throughout, with non-linked attributes covered and linked attributes left out. For an investigation, the question of who added an account to Domain Admins, or removed one, still belongs to events [4728, 4732 and 4756](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4728) and their removal counterparts 4729, 4733 and 4757.

## Useful for triage, at a cost

[Audit Directory Service Changes](https://learn.microsoft.com/windows/client-management/mdm/policy-csp-audit#dsaccess_auditdirectoryservicechanges) is off by default, and event 5136 also needs SACLs on the objects, so many environments keep no record of who changed an attribute. This attribute gives anyone who can read the object a first answer, but only on the DC where the change originated. It keeps only the last writer per attribute, without a timestamp, old value or history. A later write over SAMR replaces that attribution, so the attribute helps with triage and does not replace audit logs as evidence.

Any authenticated user could read it in my tests, so an attacker can also learn who administers which objects. `msDS-ReplAttributeMetaData` never revealed that, because it names only the originating DC. Microsoft documents that [base-schema attributes](https://learn.microsoft.com/windows/win32/ad/restrictions-on-schema-extension) cannot be made defunct, so if the attribute ships as it is, these trade-offs ship together and stay.

## A few suggestions while it is in preview

Because the attribute is still in Insider Preview, a few observations from these tests may be useful before it ships, in the same way the original comment was. Covering linked attributes, starting with `member`, would answer the question investigators most often bring to Active Directory. Where the DC knows the caller during a SAMR call or a password fallback, recording that identity would close the remaining gap. Until then, documenting the current behaviour would stop a DC identity from being read as the DC acting on its own. Restricting who can read the attribute, or at least documenting that any authenticated user can, would balance its forensic value against what it reveals to an attacker. Declaring the attribute multi-valued (`isSingleValued: FALSE`) would let `Get-ADObject` and `Get-ADUser` return every entry instead of silently dropping all but one. A short public description of the value format and its replication behaviour would let other tools read it with confidence.

## Reading it today

Until that behaviour is documented, a short rule covers it: if the attribute names a SID, that principal was the last to change that attribute over LDAP. If it names a DSA GUID, compare it with the `objectGUID` of the NTDS Settings object that `dsServiceName` points to on the RootDSE of the DC you queried. If it names another DC, ask that DC, if it still exists, because only the originating DC records the SID. If it names the DC you asked, or the attribute is a group's `member`, the event logs are still where the answer lives. Even within those boundaries on these two Insider Preview builds, pairing replication metadata with `msDS-ObjectModifyMetaData` finally lets an Active Directory object answer not just *when* an attribute changed and *where*, but *who* changed it.
