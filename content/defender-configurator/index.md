+++
title = 'Defender Configurator'
description = 'A free PowerShell tool to onboard a new Microsoft Defender tenant: compare it with your blueprint, apply what you approve and keep a before/after report.'
draft = false
ShowToc = true
ShowReadingTime = false
ShowBreadCrumbs = false
ShowShareButtons = false
ShowPostNavLinks = false
[cover]
  image = 'apply-blueprints.png'
  alt = 'Defender Configurator comparing all blueprint menus with a sample tenant'
  hiddenInSingle = true
+++

Every new Microsoft Defender tenant starts with the same hours of clicking through the Defender portal, Intune and Exchange Online. And afterwards it is hard to prove what you actually configured.

**Defender Configurator** is a free, open source PowerShell 7 tool with a graphical interface that makes this onboarding repeatable. You describe your standard once as blueprints and each customer in one file. The tool reads the tenant, shows exactly where it differs, applies only what you tick and writes a before/after report for the customer file.

![The Apply Blueprints page comparing all menus with a sample tenant](apply-blueprints.png "Apply Blueprints with All menus, compared with a sample tenant")

[**Download it on GitHub**](https://github.com/v3rtho/DefenderConfigurator) · MIT License

## How it works

1. **Sign in** to the customer tenant: the Defender portal, Microsoft Graph for Intune and Exchange Online for email. Each sign-in is separate, and the tenant you are working on is always shown at the top.
2. **Compare.** Choose a blueprint, or *All menus*, and click *Read Tenant and Compare*. Every setting shows *Matches*, *Differs* or why it cannot be set (a missing licence, for example).
3. **Apply.** Tick the settings to change. The confirmation shows the tenant and every change, with a warning where a setting has a large effect.
4. **Report.** Save an HTML report with the changes (before and after) and the full comparison.

## Blueprints and customer files

A **blueprint** is a JSON file with the settings that fit any tenant, one per menu: Defender portal, Endpoints, Identities, Cloud Apps, and Email and Collaboration. Each setting has its value and the reason, and that reason appears in the tool and in the report.

```json
{
  "menu": "Identities",
  "name": "Identities blueprint",
  "version": "1.0",
  "settings": [
    { "area": "MdiFeatures", "name": "IsAutoWindowsAuditingEnabled", "value": true, "reason": "..." }
  ]
}
```

A **customer file** holds what belongs to one customer: device groups, device tags and tag rules, MDI directory accounts, Defender roles, managed domains, IP ranges, the reporting mailbox, priority accounts, and the blueprint values this customer wants differently. With a tenant ID in the file, nothing of that customer is ever applied to another tenant. Applying a customer file only adds what is missing; it never removes anything.

## What it covers

| Area | What you can do |
| --- | --- |
| Defender portal | Preview features and unified RBAC: roles from templates or your own selection of permissions, assigned to Entra ID groups |
| Endpoints | Advanced features (EDR in block mode, tamper protection, and so on), device groups, manual device tags, rule-based tag rules and the enforcement scope of security settings management |
| Intune | Defender Antivirus, forgotten Defender settings, ASR rules, Exploit Protection, App and Browser Isolation and Application control policies, a comparison of existing antivirus policies with the baseline, and an HTML document of your endpoint security policies |
| Identities | Sensor health and coverage, automatic Windows auditing and sensor activation, gMSA directory accounts and the action account |
| Cloud Apps | A check of what new tenants often miss, app connectors and Microsoft 365 components, file monitoring, user enrichment, Enforce app access, managed domains and IP ranges |
| Email and Collaboration | Microsoft's Standard or Strict anti-phishing, anti-spam, anti-malware, Safe Attachments and Safe Links policies, your own policies from a JSON file, user reported settings, Teams protection, priority accounts, user tags and MDO automation |

Intune policies are created **without an assignment**, and existing Intune and email policies are never changed.

![Existing antivirus policies compared with the baseline, with sample policies](av-compare.png "Existing Intune antivirus policies compared with the baseline (sample data)")

## Safe by design

The tool is built for tenants that are not yours, so every change follows the same pattern:

- **Confirm**: nothing changes until you confirm, and the confirmation names the tenant.
- **Read again**: just before writing, the tool reads the tenant again and only writes what still differs.
- **Check the tenant**: the tenant is checked in the same call as the change. If the Defender and Exchange sessions belong to different tenants, it refuses to apply.
- **Read back**: afterwards every setting is read again and verified. A setting the portal refuses is reported as *Not applied*.

## Requirements

- Windows with **PowerShell 7**.
- For the Defender portal pages: the community module [XDRInternals](https://github.com/MSCloudInternals/XDRInternals) (the tool offers to install it) and an account such as Security Administrator.
- For the Intune pages: Microsoft Graph with `DeviceManagementConfiguration.ReadWrite.All`, through your own sign-in or a service principal.
- For the email pages: the ExchangeOnlineManagement module, version 3.0 or later. Safe Attachments, Safe Links and impersonation protection need Defender for Office 365.

Start it with:

```powershell
pwsh -File .\DefenderConfigurator.ps1
```

The README on GitHub has the full list of permissions, and APIs.md lists every service and endpoint the tool contacts.

## A word about unofficial APIs

Many Defender portal settings have no public API. For those, the tool builds on XDRInternals and on requests recorded from the Defender portal itself, sent exactly the way the portal sends them. Microsoft does not document or support these APIs, so a portal update can break a setting without warning. Always check the result in the portal.

## Feedback

Found a bug or have an idea? Open an issue on [GitHub](https://github.com/v3rtho/DefenderConfigurator) or [contact me](/contact/). Defender Configurator is released under the MIT License and provided as is, without warranty.
