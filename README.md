> **Unofficial: set up by a friend, not by Taylor'd Wraps.** It is still finding its fit with what the shop is doing, and becomes the shop's only if the shop takes the keys. The shop's own site,
> <https://taylordwraps.com>, is the real one. One word from the shop hands this home over or takes it down.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner/banner-dark.svg">
  <img src="banner/banner-light.svg" alt="Taylor'd Wraps on GitHub: the public copy of the shop's procedures" width="100%">
</picture>

# Taylor'd Wraps · procedures, the public copy

![Kind](https://img.shields.io/badge/Kind-public_copy-ec4899?style=flat-square)
![Edits](https://img.shields.io/badge/Pages-arrive_by_sync_only-9d174d?style=flat-square)
![Changed](https://img.shields.io/badge/Changed-2026--11--01-be185d?style=flat-square)
![For](https://img.shields.io/badge/For-visitors-64748b?style=flat-square)

A **procedure** says how an approved thing is done, step by step, so a person or their helper can do it without the
author in the room. These are the ones that say how Taylor'd Wraps' home on GitHub is looked after. A friend built that
home for the shop as [a gift, the shop's to change or take down](https://taylordwraps.github.io/#gift). They are not how
the shop wraps a vehicle: that is the shop's own, at [taylordwraps.com](https://taylordwraps.com).

[Back to the front door](https://taylordwraps.github.io/) · [the reading room](https://taylordwraps.github.io/reading-room-public/)

## The procedures

New here? Start with **SOP-COM-001** (*your first hour*) and **SOP-OPS-001** (*how a change travels*).

| | What it says | Read it |
| --- | --- | --- |
| SOP-COM-001 | New to GitHub: your first hour | [page](./COM/SOP-COM-001-new-to-github-your-first-hour.md) · [PDF](./pdf/COM/SOP-COM-001-new-to-github-your-first-hour.pdf) |
| SOP-COM-002 | Apple account recovery: for the people who hold your keys | [page](./COM/SOP-COM-002-apple-account-recovery.md) · [PDF](./pdf/COM/SOP-COM-002-apple-account-recovery.pdf) |
| SOP-GOV-001 | Who reads the reading room: two owners, one readers team | [page](./GOV/SOP-GOV-001-who-reads-the-reading-room.md) · [PDF](./pdf/GOV/SOP-GOV-001-who-reads-the-reading-room.pdf) |
| SOP-GOV-002 | GitHub collaboration: organizations, teams, issues, discussions, pull requests, projects, Pages | [page](./GOV/SOP-GOV-002-github-collaboration.md) · [PDF](./pdf/GOV/SOP-GOV-002-github-collaboration.pdf) |
| SOP-IT-001 | When a change is late: the lab's network stalls, and why the websites don't | [page](./IT/SOP-IT-001-vpn-dns-resolver-stalls.md) · [PDF](./pdf/IT/SOP-IT-001-vpn-dns-resolver-stalls.pdf) |
| SOP-IT-002 | Reading room and helper access: nothing to sign up for, and a room kept ready | [page](./IT/SOP-IT-002-reading-room-and-helper-access.md) · [PDF](./pdf/IT/SOP-IT-002-reading-room-and-helper-access.pdf) |
| SOP-IT-003 | Local by default: what stays in the shop's own browser | [page](./IT/SOP-IT-003-local-by-default.md) · [PDF](./pdf/IT/SOP-IT-003-local-by-default.pdf) |
| SOP-IT-004 | Tripwires, firewalls and shields: every layer between a keystroke and a public page | [page](./IT/SOP-IT-004-tripwires-firewalls-and-shields.md) · [PDF](./pdf/IT/SOP-IT-004-tripwires-firewalls-and-shields.pdf) |
| SOP-IT-005 | Dependabot, by the fleet: who takes the updates, and what a helper checks before merging one | [page](./IT/SOP-IT-005-dependabot-by-the-fleet.md) · [PDF](./pdf/IT/SOP-IT-005-dependabot-by-the-fleet.pdf) |
| SOP-IT-006 | Renaming a local folder: what is filed under its old name, and how to move it all | [page](./IT/SOP-IT-006-renaming-a-local-folder.md) · [PDF](./pdf/IT/SOP-IT-006-renaming-a-local-folder.pdf) |
| SOP-IT-007 | The machine's three guards: FileVault, a VPN, an antivirus | [page](./IT/SOP-IT-007-the-machines-three-guards.md) · [PDF](./pdf/IT/SOP-IT-007-the-machines-three-guards.pdf) |
| SOP-IT-008 | Disk Utility and sparse images: volumes, containers, snapshots, and an encrypted folder you can carry | [page](./IT/SOP-IT-008-disk-utility-and-sparse-images.md) · [PDF](./pdf/IT/SOP-IT-008-disk-utility-and-sparse-images.pdf) |
| SOP-IT-009 | Cold storage: data and wallets | [page](./IT/SOP-IT-009-cold-storage-data-and-wallets.md) · [PDF](./pdf/IT/SOP-IT-009-cold-storage-data-and-wallets.pdf) |
| SOP-IT-010 | How we keep our data: retention, backups, archives | [page](./IT/SOP-IT-010-how-we-keep-our-data.md) · [PDF](./pdf/IT/SOP-IT-010-how-we-keep-our-data.pdf) |
| SOP-OPS-001 | How a change travels: Taylor's word, Kenney, the workshop, the two public websites | [page](./OPS/SOP-OPS-001-how-a-change-travels.md) · [PDF](./pdf/OPS/SOP-OPS-001-how-a-change-travels.pdf) |
| SOP-OPS-002 | Pull requests and Promotes: who makes the change, who says yes, why the record is kept whole | [page](./OPS/SOP-OPS-002-pull-requests-and-promotes.md) · [PDF](./pdf/OPS/SOP-OPS-002-pull-requests-and-promotes.pdf) |
| SOP-OPS-003 | Private houses everything, public lanes witness | [page](./OPS/SOP-OPS-003-private-houses-everything-public-lanes-witness.md) · [PDF](./pdf/OPS/SOP-OPS-003-private-houses-everything-public-lanes-witness.pdf) |

[LEGEND](./LEGEND.md) says how each repository is guarded.

## How the pages get here

Every procedure is written in a private repository. Only the paths on its list (`PUBLIC-ALLOWLIST.txt`) are copied here,
by a machine, after a tripwire has read every file.

- **Allowlist, not exclude list.** A procedure is private until an owner lists it. Forgetting to list one leaves it
  private: the safe failure.
- **Every file is read before it leaves.** Text, the words inside every PDF, the text inside office files; anything a
  machine cannot read waits until a person has opened it and said so. Keys, agent notes and legal folders never leave.

| This repository holds | Written by |
| --- | --- |
| this `README.md` (with its list above), `banner/`, `LICENSE`, `LICENSE-CONTENT` | by hand, by pull request |
| every other file (the procedures, their PDFs, `assets/icons/`) | the automatic copy only; never edited here |

The welcome deck is on the home's profile: [github.com/taylordwraps](https://github.com/taylordwraps).

<sub>Taylor'd Wraps on GitHub · code MIT, words CC BY-SA 4.0 (`LICENSE`, `LICENSE-CONTENT`); Taylor'd Wraps' name and marks belong to the shop.</sub>
