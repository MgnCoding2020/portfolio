---
title: "Recovering a Home PC After a Secure Boot Failure, Then Locking It Down Against Scams"
card_title: Home PC recovery and scam hardening
slug: pc-recovery-secure-boot
summary: "An HP all-in-one that wouldn't boot, traced to Microsoft's 2026 Secure Boot certificate change rather than a hardware fault, recovered without replacing anything, then hardened against tech-support scams for an older user."
date: 2026-11
status: "Real-world use"
verified: "Done hands-on at the PC in late November 2026. Each control was checked on the device at its own status or settings page, and eight of nine passed a live test using harmless test addresses published by Microsoft and Cloudflare. The ninth, Edge's Scareware blocker, is verified by configuration only, because Microsoft publishes no test page for it. Featured with the owners' permission; names and personal details are withheld, and the screenshots show only the device. A check-in with the household in late December 2026 found everything still working."
verified_summary: "Checked on the device in late November 2026: eight of nine controls passed live tests, the ninth by configuration. Featured with the owners' permission, names withheld."
audience: [endpoint, security]
stack: [Windows 11 Home, UEFI / Secure Boot, PowerShell, Windows Update, Microsoft Edge]
featured: 2
---

## At a glance

- **Problem:** A family member's HP all-in-one showed "Secure Boot Violation — Invalid signature detected," then "Boot Device Not Found (3F0)." A previous technician's hardware tests had all passed, but they couldn't reinstall Windows and told the owners they'd need a new PC. The owners are an older couple, more likely than most to fall for a simple phishing attempt or a fake "call this number" pop-up.
- **What I built:** A recovery that got the PC booting and fully patched without replacing hardware, a deliberate block on a risky firmware update, and layered browser and Windows controls between the user and a tech-support scam.
- **Evidence:** the root cause confirmed with a PowerShell check of the firmware's signature database; the firmware updates hidden and confirmed with a hidden-updates query; each control tested or checked on the device.
- **Status:** Real-world use, on a family member's PC. Names withheld.

## The problem

A previous technician ran full hardware diagnostics, tried to reinstall Windows 11, and when that failed, told the owners the PC wasn't recoverable and they would need to buy a new one. Before accepting that, I researched the red error on the screen. It turned out the PC was recoverable, and fairly easily.

The symptoms looked like a dead drive, but the hardware tests said otherwise. Passing diagnostics plus a signature error pointed to a trust problem. Microsoft is replacing its 2011 Secure Boot certificates, which begin expiring in June 2026, and Windows Update had installed a boot loader signed with the new Windows UEFI CA 2023 certificate. This PC's firmware was HP BIOS F.33 from 2021, which didn't trust that certificate. Once the boot loader was rejected, the firmware had nothing it was allowed to start, hence the 3F0 error. Current Windows install media uses the same newly signed boot loader, which is why the earlier reinstall failed too.

<figure>
<img src="/img/pc-recovery-secure-boot/secure-boot-violation.webp" alt="A red firmware dialog at power-on titled Secure Boot Violation, reading: Invalid signature detected. Check Secure Boot Policy in Setup. One OK button." width="1600" height="404">
<figcaption>The first screen at power-on. After OK, the firmware reported "Boot Device Not Found (3F0)": it had rejected the only thing it could start.</figcaption>
</figure>

The work had real limits. Windows 11 Home has no Group Policy Editor and isn't managed by a company, so several standard controls don't apply. The household asked for no new passwords and no change to how they sign in.

## What I built

<figure>
<svg viewBox="0 0 761 176" role="img" aria-labelledby="dtitle-pcr ddesc-pcr" xmlns="http://www.w3.org/2000/svg">
  <title id="dtitle-pcr">The stages of a tech-support scam, and the control at each one</title>
  <desc id="ddesc-pcr">Four stages run left to right: a bad site loads, the page takes over the screen, fake warnings come back later, and a fake technician connects remotely. Under each stage is the control that stops it: filtered DNS, ad blocking and SmartScreen; the Scareware and pop-up blockers; blocked site notifications; and Quick Assist removed with Remote Assistance off.</desc>
  <defs>
    <marker id="mb-pcr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--brand)"/>
    </marker>
  </defs>
  <rect x="10" y="20" width="165" height="46" rx="8" fill="var(--surface)" stroke="var(--brand)" stroke-width="1.5"/>
  <text x="92.5" y="43" text-anchor="middle" dominant-baseline="middle" font-family="var(--font-sans)" font-size="13.5" fill="var(--text)">Bad site loads</text>
  <rect x="203" y="20" width="165" height="46" rx="8" fill="var(--surface)" stroke="var(--brand)" stroke-width="1.5"/>
  <text x="285.5" y="43" text-anchor="middle" dominant-baseline="middle" font-family="var(--font-sans)" font-size="13.5" fill="var(--text)">Takes over screen</text>
  <rect x="396" y="20" width="165" height="46" rx="8" fill="var(--surface)" stroke="var(--brand)" stroke-width="1.5"/>
  <text x="478.5" y="43" text-anchor="middle" dominant-baseline="middle" font-family="var(--font-sans)" font-size="13.5" fill="var(--text)">Comes back later</text>
  <rect x="589" y="20" width="165" height="46" rx="8" fill="var(--surface)" stroke="var(--brand)" stroke-width="1.5"/>
  <text x="671.5" y="43" text-anchor="middle" dominant-baseline="middle" font-family="var(--font-sans)" font-size="13.5" fill="var(--text)">"Technician" connects</text>
  <line x1="175" y1="43" x2="203" y2="43" stroke="var(--brand)" stroke-width="1.5" marker-end="url(#mb-pcr)"/>
  <line x1="368" y1="43" x2="396" y2="43" stroke="var(--brand)" stroke-width="1.5" marker-end="url(#mb-pcr)"/>
  <line x1="561" y1="43" x2="589" y2="43" stroke="var(--brand)" stroke-width="1.5" marker-end="url(#mb-pcr)"/>
  <rect x="10" y="100" width="165" height="62" rx="8" fill="var(--surface)" stroke="var(--text-muted)" stroke-width="1.5"/>
  <text x="92.5" y="131" text-anchor="middle" font-family="var(--font-sans)" font-size="12.5" fill="var(--text)"><tspan x="92.5" dy="-9">Filtered DNS, ad</tspan><tspan x="92.5" dy="17">blocking, SmartScreen</tspan></text>
  <rect x="203" y="100" width="165" height="62" rx="8" fill="var(--surface)" stroke="var(--text-muted)" stroke-width="1.5"/>
  <text x="285.5" y="131" text-anchor="middle" font-family="var(--font-sans)" font-size="12.5" fill="var(--text)"><tspan x="285.5" dy="-9">Scareware blocker,</tspan><tspan x="285.5" dy="17">pop-up blocking</tspan></text>
  <rect x="396" y="100" width="165" height="62" rx="8" fill="var(--surface)" stroke="var(--text-muted)" stroke-width="1.5"/>
  <text x="478.5" y="131" text-anchor="middle" font-family="var(--font-sans)" font-size="12.5" fill="var(--text)"><tspan x="478.5" dy="-9">Site notifications</tspan><tspan x="478.5" dy="17">blocked</tspan></text>
  <rect x="589" y="100" width="165" height="62" rx="8" fill="var(--surface)" stroke="var(--text-muted)" stroke-width="1.5"/>
  <text x="671.5" y="131" text-anchor="middle" font-family="var(--font-sans)" font-size="12.5" fill="var(--text)"><tspan x="671.5" dy="-9">Quick Assist removed,</tspan><tspan x="671.5" dy="17">Remote Assistance off</tspan></text>
  <line x1="92.5" y1="66" x2="92.5" y2="100" stroke="var(--text-muted)" stroke-width="1.5"/>
  <line x1="285.5" y1="66" x2="285.5" y2="100" stroke="var(--text-muted)" stroke-width="1.5"/>
  <line x1="478.5" y1="66" x2="478.5" y2="100" stroke="var(--text-muted)" stroke-width="1.5"/>
  <line x1="671.5" y1="66" x2="671.5" y2="100" stroke="var(--text-muted)" stroke-width="1.5"/>
</svg>
<figcaption>A scam has to get past every stage to work. Each stage has its own control underneath it.</figcaption>
</figure>

**Recovery.** In the BIOS I turned Secure Boot off, left Legacy Support off (Windows 11 needs UEFI) and kept the keys intact. Windows went straight into setup: the previous technician's reinstall had been waiting all along, and it finished once the firmware let it start. I declined the optional data-sharing settings and the restore from another household PC, so nothing was carried over into a machine I was about to lock down. Then I installed every Windows update one at a time, except the HP firmware.

**Confirming the cause.** A PowerShell check of the firmware's signature database came back `False` for the 2023 certificate, which confirmed the diagnosis.

<figure>
<img src="/img/pc-recovery-secure-boot/certificate-check-false.webp" alt="An administrator PowerShell window. A Get-SecureBootUEFI db check for 'Windows UEFI CA 2023' returns False; the Secureboot AvailableUpdates registry value is 0x0; and a Get-WinEvent search for Secure Boot events 1795, 1796, 1801 and 1808 finds no matching events." width="1600" height="640">
<figcaption>Three checks in one window: the 2023 certificate is not in the firmware's database, no certificate update is queued, and Windows has logged no Secure Boot update events.</figcaption>
</figure>

**Hardening.** The aim was less to look at, not only fewer threats. The owners are more likely than most to click a convincing pop-up or call a number on the screen, and even legitimate sites are full of ads, pop-ups and notification prompts that look official. So every layer removes noise as well as blocking known-bad sites: the fewer things that appear on screen, the fewer there are to fall for.

The controls follow a scam from start to finish, as in the diagram. Edge uses Cloudflare's filtered DNS (malware-blocking, widened after testing to block adult content too), uBlock Origin Lite, SmartScreen and enhanced security mode. The Scareware blocker was off by default on this PC, because Edge only turns it on automatically for machines with 5 or more CPU cores, so I turned it on. Site notifications are blocked. Quick Assist is uninstalled and Remote Assistance is off, and Windows 11 Home can't accept incoming Remote Desktop anyway. Edge sync is off on this PC only, so nothing spreads to the other household laptop. Sign-in, passwords, favorites and saved logins stayed as they were.

One change costs nothing and closes a common scam outright. The antivirus has a lifetime license, so I turned off its marketing and subscription notifications. Any "your antivirus has expired" message on this PC is now fake by definition, which gives the household a rule that's easy to remember.

## Decisions and trade-offs

- **Chose to turn Secure Boot off rather than reinstall or replace hardware,** because it was the least invasive fix, fully reversible, and the only option that addressed the actual cause.
- **Chose to block the HP firmware updates Windows offered rather than install them.** HP's forums document boot loops on this board family after BIOS updates pushed through Windows Update. A hardware check showed a Ryzen 3 CPU on a board reporting 86F3, the same combination behind those reports, so I hid both firmware offers through the Windows Update API.
- **Chose to leave Secure Boot off for now rather than turn it back on.** Turning it on without the 2023 certificate would bring back the boot failure. The risk accepted is losing pre-boot protection, which is low for a home PC compared with the scam risk being addressed.
- **Chose layered browser and Windows controls over a separate admin account for now,** because the owners asked for no new passwords, so I chose controls that work without them doing anything differently. The separate account is still on the list.

## What went wrong, and what I changed

**A setting that looked right didn't work.** I set a registry value to stop Windows Update offering drivers and firmware, and it read back correctly. After a restart, Windows still offered the firmware it had already queued, plus a newer BIOS. What actually worked was hiding those specific updates through the Windows Update API, confirmed with a query.

**A policy that doesn't apply on Home.** I tried removing SmartScreen's "Continue anyway" button through a registry policy. The write succeeded, but `edge://policy` showed it as an error and ignored it. Microsoft only honors that policy on company-managed PCs. The lesson I now apply to every change: check the documentation for edition limits first, then confirm the status, because a successful registry write only proves the value was saved.

**A near-miss.** When the newer BIOS appeared, I first suggested it might be the proper fix for the certificate problem. Checking the CPU and board ID showed it was the combination behind the bricked-board reports, so I reversed that before anything was installed. I now check the hardware identity before touching firmware.

<figure>
<img src="/img/pc-recovery-secure-boot/firmware-updates-hidden.webp" alt="PowerShell querying the Windows Update API for hidden updates. Two titles are listed: HP Inc. - Firmware - 15.33.0.0, and HP Inc. Firmware Driver Update (15.56.0.0)." width="1600" height="240">
<figcaption>The check that the fix held: both HP firmware offers are hidden, so a later "install all" can't pick them up.</figcaption>
</figure>

## What's verified, and what isn't

- **Passed a live test:** filtered DNS (with a control lookup against Cloudflare's unfiltered resolver to prove the filter did the blocking), SmartScreen for sites and downloads, the pop-up blocker, blocked notifications, uBlock Origin Lite, the firmware hide, and an antivirus scan.
- **Verified by configuration only:** Edge's Scareware blocker, because Microsoft publishes no test page for it. I didn't build a fake scam page to test it, since a convincing one would work as a real scam.
- **A gap worth knowing:** SmartScreen's "suspicious site" tier only shows a warning badge and still loads the page, so that tier depends on the user noticing it.
- **Not done:** Secure Boot is still off, and there's no separate admin account yet. A check-in in late December found no problems, but that's the household's report, not a re-test.

<figure>
<img src="/img/pc-recovery-secure-boot/dns-control-test.webp" alt="Two Resolve-DnsName lookups of malware.testcategory.com. Against Cloudflare's filtered resolver 1.1.1.2 it returns 0.0.0.0 and ::. Against the unfiltered resolver 1.1.1.1 it returns real Cloudflare IPv4 and IPv6 addresses." width="1600" height="560">
<figcaption>The control lookup. The same test domain resolves normally without the filter and to 0.0.0.0 with it, so the block came from the filter, not from the domain being down.</figcaption>
</figure>

## What I'd do next

- Block downloads in Edge, so a "technician" can't talk the user into installing a remote-access tool.
- Try Microsoft's Secure Boot recovery tool from a USB stick to add the 2023 certificate, then turn Secure Boot back on.
- Add router-level malware-blocking DNS, so every device in the home is covered.
- Turn on two-step verification for the shared Microsoft account and set up backups.

People-side controls matter as much as the technical ones: a note on the monitor saying warnings with a phone number are fake, and a household rule that no real company calls to fix a computer or asks for gift cards.

I diagnosed the problem and found the fix myself, and used AI to help write it up faster and more cleanly. Every command was run and verified on the device.
