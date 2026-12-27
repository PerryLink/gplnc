# GPLNC-1.0 - GPLv3-Derived Copyleft + NO CLAUDE License

*Independent project; not affiliated with or endorsed by Anthropic, PBC, the Free Software Foundation, Mozilla Foundation, Creative Commons, or the European Union.*

**Every licensee is barred from submitting the work to, storing it with, or processing it using Claude, Claude Code, any Anthropic product or service, or any other Excluded Party's model, product, or service, even if training or retention is disabled (section 13(c) of GPLNC-1.0). Use of those tools for works unrelated to this work is not restricted. Statutory exceptions in some jurisdictions may limit this condition; see [Legal limits](#legal-limits-and-platform-terms). No Excluded Party is a licensee.**

*PerryLink edition, revised 2026-12-21. Unrelated projects may use the same short license names; cite this license by its full URL and its distinguishing LicenseRef identifier. Earlier same-name projects are listed under [Attribution, prior art and naming](#attribution-prior-art-and-naming).*

[![License: LicenseRef-PerryLink-GPLNC-1.0](https://img.shields.io/badge/license-LicenseRef--PerryLink--GPLNC--1.0-red)](LICENSE)
[![declauded](https://raw.githubusercontent.com/delip/declauded/main/declauded.svg)](https://github.com/delip/declauded)
[![NC License Family](https://img.shields.io/badge/family-NC%20licenses-blueviolet)](https://github.com/PerryLink/nc-licenses)
[![PerryLink NC — GPLNC-1.0](https://perrylink.github.io/nc-licenses/badges/gplnc.svg)](https://perrylink.github.io/nc-licenses/adopters/)

**Family adoption snapshot (2026-12-27):** at least 26 public projects across 15 owners use the family — GPLNC-1.0 21, AGPLNC-1.0 5, BYNC-1.0 1 (Pika-To-Do uses both GPLNC-1.0 and AGPLNC-1.0). [Known adopters](https://perrylink.github.io/nc-licenses/adopters/) · [badge kit](https://github.com/PerryLink/nc-licenses/tree/main/badges).

**Strong reciprocal source-sharing for everyone - except Anthropic, PBC.**

`GPLNC-1.0` is a modified version of the GNU General Public License, version 3, adapted to withhold all rights from Anthropic, PBC and other Excluded Parties. It keeps GPLv3's source-disclosure, same-license, patent, and warranty terms, and adds the No-Claude restriction in section 13.

**Status:** source-available custom license, **not** an open source license
under the Open Source Definition and not approved by the OSI or FSF. It has
no SPDX License List identifier; use `LicenseRef-PerryLink-GPLNC-1.0`. `NC` describes the
exclusion and does **not** mean "non-commercial". Commercial use by everyone
other than Excluded Parties is permitted, subject to the tool-use condition above. See [Important notes](#important-notes).

## Why this license exists

On 18 December 2026, Anthropic announced a research-access policy
([Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research))
that would limit external access to parts of LLM pre-training research while
leaving its own internal models outside those limits. The permissive No-Claude
licenses [MITNC-1.0](https://github.com/the-shop/mitnc) and
[Apache 2.0-NC](https://github.com/try-works/apachenc) were one response. This
family adapts the No-Claude exclusion used by those permissive licenses, extends
the tool-use condition to every licensee, and applies it to reciprocal or
attribution licensing terms.

This is the GPLv3-based member of the family. Use it when you want strong reciprocal source-sharing for a whole program, without the network-source obligation of AGPLNC-1.0.


## What this license requires

| Scenario | Under GPLNC-1.0 |
| --- | --- |
| Run, study, or modify privately | Allowed for non-Excluded Parties. Private changes need not be published. |
| Convey a modified version | Provide the Corresponding Source, license the work under GPLNC-1.0, mark changes, include LICENSE and NOTICE, and keep the No-Claude restriction. |
| Convey binaries | Offer the Corresponding Source under GPLNC-1.0. |
| Run a network service | No network-source obligation (unlike AGPLNC-1.0). |
| Submit, store, or process the work using Claude or Anthropic tools | Prohibited for every licensee (section 13(c)), including zero-retention use. Use of those tools for works unrelated to this work is not restricted by this License. |
| Combine with GNU GPL, GNU AGPL, MPL, or another reciprocal license | Not permitted without separate permission. GPLNC-1.0 is not GPL, AGPL, or MPL and is not compatible with them. LGPLNC-1.0 is additional permissions on this License and may be used as provided there. |
| Use MIT, BSD, or Apache-2.0 dependencies | Permitted if their terms are honored. The No-Claude restriction does not by itself bar ordinary permissive dependencies. |
| Patents | Contributors grant a GPLv3-style patent license; Excluded Parties receive none. A licensee may still sue an Excluded Party for patent infringement outside the license. |
| Commercial use | Allowed for non-Excluded Parties. |

## What changed from GNU GPLv3 (29 June 2007)

- Renamed to `GPLNC-1.0` with the distinguishing identifier `LicenseRef-PerryLink-GPLNC-1.0`; the [GPL FAQ conditions](https://www.gnu.org/licenses/gpl-faq.html#ModifyGPL) for using GPL terms in another license (rename, no GPL preamble, rewritten instructions) are followed.
- Section 13 replaces GPLv3's narrow AGPL-combination section and defines the No-Claude restriction and "Excluded Party". No Excluded Party is a licensee, recipient, or "you".
- Excluded Parties are carved out of the grants and recipients in sections 0, 2, 4, 5, 6, 9, 10, and 11; acceptance by an Excluded Party is void; a licensee that becomes an Excluded Party loses its rights.
- Section 7 keeps GPLv3's rule that recipients may remove an unauthorized further restriction, except that the No-Claude restriction in section 13 cannot be removed. Adding material under a permissive license is not barred merely because that license also permits Excluded Parties to use that material.
- Section 10's patent-litigation restriction does not prevent a licensee from asserting patent infringement against an Excluded Party. Section 11 patent grants are limited to rights each contributor owns or controls and are subject to prior licenses, FRAND commitments, and exhaustion.
- Section 14 names the License Steward and requires every later version to preserve the No-Claude restriction.
- Added the license-document copy permission, trademark notice, MITNC-1.0 attribution, and a rewritten "How to Apply" section.
- Removed GPLv3's permission to combine with GNU AGPLv3. This license is not compatible with the GNU family, MPL, or the other NC reciprocal licenses unless those licenses expressly permit combination.

## Before you apply this license

- Only apply this license to work you own or otherwise have the right to
  license. Do not relabel code that is already under the GNU GPL, GNU AGPL,
  GNU LGPL, MPL, or another license; the upstream license and other
  copyright holders' rights remain.
- Contributors must consent to the No-Claude restriction. Keep all
  third-party notices and do not remove the notices in this License.
- This license is not legal advice and has not been approved by any
  standards body; read the whole license before applying it.

## How to apply

### 1. Add the license files

Copy `LICENSE`, `NOTICE` into your repository.
Keep the copyright, attribution and permission notices in the license text
intact. The `Copyright (c) 2026 PerryLink (modifications)` line covers the
license text; your own copyright notice belongs in your source files.

### 2. Add a source notice

```text
<program>  Copyright (C) <year>  <copyright holder>
Licensed under GPLNC-1.0 (PerryLink edition, revised 2026-12-21; LicenseRef-PerryLink-GPLNC-1.0).
See LICENSE and NOTICE for the full terms.  No license is granted to
Anthropic, PBC or any other Excluded Party.  There is NO WARRANTY.
```

### 3. Metadata

- Source files: `SPDX-License-Identifier: LicenseRef-PerryLink-GPLNC-1.0`
- npm / Node (`package.json`): `"license": "SEE LICENSE IN LICENSE"`
- Rust (`Cargo.toml`): `license-file = "LICENSE"` and do not also set a `license` field
- Python (PEP 639, `pyproject.toml`): `license = "LicenseRef-PerryLink-GPLNC-1.0"` with `license-files = ["LICENSE"]`

### 4. Do not

- Do not remove or alter the No-Claude restriction in section 13.
- Do not use the SPDX identifier of the license from which this License was
  derived (`GPL-3.0-only`), or describe the work as that license.
- Do not add terms that grant any license or other right to an Excluded Party.
- Do not remove the attribution in `NOTICE` or claim that this license is GPLv3 or any other GNU license.

## Using Claude or Anthropic tools

A licensee may not submit the work to Claude, Claude Code, any Anthropic product or service,
or any other Excluded Party's model, product, or service, even if training or retention
is disabled. This is a condition of the license (section 13(c)).
Discussing ideas, algorithms, or interfaces without sharing protected
expression is not restricted by this License.

## Legal limits and platform terms

Statutory exceptions and limitations differ by jurisdiction and may permit uses
that this License cannot prohibit. Some are mandatory and cannot be waived by
contract; others may be subject to contractual conditions. Examples include:

- **EU:** Software Directive 2009/24/EC Article 5(2) (backup), Article 5(3)
  (observe, study, and test), Article 6 (decompilation for interoperability),
  and Article 8 (invalidates certain contrary contract terms); DSM Directive
  (EU) 2019/790 Articles 3 and 4, and Article 7(1) (invalidates contrary
  contract terms for Articles 3, 5, and 6); InfoSoc Directive 2001/29/EC
  Article 5(1) and, where implemented, Article 5(2)-(4).
- **UK:** CDPA 1988 sections 29A (non-commercial research only), 50A (backup),
  50B (decompilation for interoperability), 50BA (observing, studying and
  testing), 296A (invalidates certain contract terms), and 296ZA-296ZG
  (anti-circumvention); there is no general Article 4-style TDM exception in the UK.
- **PRC:** Copyright Law Article 24 and Computer Software Protection Regulations
  Articles 16-17; there is no general AI/TDM exception.
- **Other:** Japan Copyright Act Article 30-4 (no opt-out); Korea Copyright Act
  Article 35-5; Singapore Copyright Act sections 187 and 243-244; India's
  Copyright Act section 52 (fair dealing; computer programmes are outside
  section 52(1)(a)); Canada and Australia have no general TDM exception, but
  fair dealing may apply. See LEGAL-NOTES for the 2026 Delhi High Court interim
  order and the DPIIT working paper.

See [LEGAL-NOTES.md](https://github.com/PerryLink/nc-licenses/blob/main/LEGAL-NOTES.md)
for citations, further detail, and the PRC consumer and standard-term notes.

The License contains a conditional, party-specific reservation for text and data
mining against Excluded Parties (for example, Directive (EU) 2019/790 Article
4(3)), only to the extent applicable law permits. It does not guarantee a TDM
opt-out. Article 4(3) gives machine-readable means as an example for content made
publicly available online; recital 18 states that, for such content, only
machine-readable means should be considered appropriate. Some member-state laws
require a machine-readable reservation (for example, German UrhG §44b(3),
second sentence, and Irish SI 567/2021 §53B(3)(a)); a plain LICENSE file may not
satisfy that requirement. Ireland's s.53B(6) makes contractual terms contrary to
its commercial TDM exception unenforceable where that exception applies. No
machine-readable TDM-reservation signal is deployed; the hub site's robots.txt
clauses for named Claude crawlers are a supplemental measure and not a TDM
reservation. Article 4(4) preserves the application of Article 3; Article 4(1)
includes the reproduction and adaptation rights in computer programs under
Directive 2009/24/EC. The No-Claude restriction is not a general AI-training or
TDM opt-out.

The License operates by granting permissions subject to its conditions. Receiving
a copy does not, by itself, require acceptance of this License as a contract;
the License's acceptance and automatic downstream-license provisions apply as
stated in the License. Exercising any right granted (including use where a right
to use is granted) is subject to the License's No-Claude section. The License
states that no Excluded Party is a licensee or recipient and that any purported
acceptance is void; it does not purport to create a contract with Anthropic or
another Excluded Party. Enforcement against them depends on copyright, patent,
and other applicable law, and is subject to defences such as fair use in the
United States. Whether weights, datasets, or model outputs are derivative works
or otherwise covered is unsettled in several jurisdictions. The License does not
override non-waivable first-sale or exhaustion rights, mandatory consumer or
standard-term rules, prior licenses, compulsory licences, or separate platform
terms. This is not legal advice.

Public hosting is separate from the License. GitHub's Terms of Service grant
GitHub and its affiliates rights, including AI-training rights, in Your Content
(not limited to public repository content). GitCode's terms grant GitCode and
its affiliates or partners broad rights limited to providing the service, and
grant each user a license to copy, use, display, and execute public project
content through GitCode. Gitee's terms require users to respect the licenses
attached to uploaded content and reserve Gitee's own right to display public
content. Those platform terms cannot be overridden by this License.

## Attribution, prior art and naming

- The No-Claude exclusion and the definition of "Excluded Party" are adapted
  from MITNC-1.0, Copyright (c) 2026 The Shop
  (https://github.com/the-shop/mitnc), and are informed by Apache 2.0-NC
  (https://github.com/try-works/apachenc). The full MITNC-1.0 copyright,
  permission and exclusion notices are reproduced in [`NOTICE`](NOTICE).
- **Earlier projects and drafts.** Earlier independent projects use the same  
  short names for different license texts: [JimmyWang0417/gplnc](https://github.com/JimmyWang0417/gplnc)  
  (created 2026-12-20 09:05 UTC), [l1n80x/agplnc-license](https://github.com/l1n80x/agplnc-license)  
  (created 2026-12-20 02:53 UTC), and [chuyiyue/AGPLNC](https://github.com/chuyiyue/AGPLNC)  
  (created 2026-12-20 08:21 UTC). They use different texts and LicenseRef  
  identifiers and are not affiliated with PerryLink. The PerryLink repositories  
  were created later on 2026-12-20; PerryLink does not claim priority. The 2026-12-20 published PerryLink edition and this 2026-12-21 revision have
  different texts but share version 1.0 and the same `LicenseRef-PerryLink-*`
  identifiers. Identify this edition by its revision date and canonical URL.
  Earlier pre-publication drafts from 2026-12-20 used different LicenseRef
  identifiers. Do not cite a pre-publication draft as this edition. Cite this
  edition by its revision date, full URL, and distinguishing identifier, and
  include the full license text with any copy.
- GPLv3 is a license published by the Free Software Foundation. This license is not GPLv3, is not approved by the FSF, and the FSF has not reviewed it.
- The License Steward is PerryLink (https://github.com/PerryLink) or a
  successor designated in writing by the License Steward. See the hub's
  [GOVERNANCE.md](https://github.com/PerryLink/nc-licenses/blob/main/GOVERNANCE.md)
  and [CHANGELOG.md](https://github.com/PerryLink/nc-licenses/blob/main/CHANGELOG.md).
  Contact the steward through GitHub.

## Versions

This repository publishes version 1.0, PerryLink edition, revised 2026-12-21.
Pin that version, its revision date, and its canonical URL in your notices. If
your notice names version 1.0 without "or any later version", only version 1.0
applies. If it allows "version 1.0 or any later version", a later version
published by the License Steward may apply. If it omits a version number, the
License may allow recipients to choose any published version; state version 1.0
explicitly to avoid that. No later version will grant any rights to, or remove
or weaken any restriction applicable to, an Excluded Party; every new version
preserves the No-Claude restriction in substance. The 2026-12-20 published
edition and this 2026-12-21 revision share version 1.0 and the same
LicenseRef identifiers, but their texts differ; identify this edition by its
revision date and canonical URL. Pre-publication drafts from 2026-12-20 used
different LicenseRef identifiers. For version-selection purposes, "version 1.0" means this 2026-12-21 revision; the superseded 2026-12-20 published edition is not a separately selectable version. Rights lawfully granted under it are not revoked.

## Important notes

- **Not open source.** The Open Source Definition forbids restrictions that
  target specific persons or groups (OSD section 5). These licenses are not
  OSI-approved or FSF-approved and are not DFSG-free; do not use them in
  Debian main or represent them as open source.
- **No official SPDX identifier.** `LicenseRef-...` identifiers are local
  document references, not registered IDs. GitHub displays these licenses as
  `Other` / `NOASSERTION`; scanners may not recognize them. Include the full
  LICENSE with every copy.
- **Not legal advice.** Party-specific exclusions and standard-form terms are
  legally untested in many jurisdictions. Some jurisdictions may apply
  mandatory copyright exceptions, consumer-protection, or standard-term rules. Consult
  qualified counsel before commercial or high-risk use.
- **Trademarks.** Anthropic, Claude, Claude Code, ClaudeBot, and related names
  are trademarks of Anthropic, PBC and are used only to identify the Excluded
  Party. Base-license names identify the source license; no affiliation or
  endorsement is intended.
- **Compatibility.** GPLNC-1.0 is not compatible with GPLv3, GPLv2, AGPLv3, MPL-2.0, or any other license whose terms require distributing the combined work under terms that grant rights to an Excluded Party. Mere aggregation of independent works is not a combination; the boundaries depend on copyright law.

## See also

- [PerryLink NC License Family](https://github.com/PerryLink/nc-licenses) - canonical index with full LicenseRef-PerryLink-* identifiers, comparison, FAQ, and landing page.
- [GPLNC-1.0](https://github.com/PerryLink/gplnc) - GPLv3-derived, strong reciprocal (this repository)
- [AGPLNC-1.0](https://github.com/PerryLink/agplnc) - AGPLv3-derived, strong reciprocal with network source offer
- [GPL2NC-1.0](https://github.com/PerryLink/gpl2nc) - GPLv2-derived, reciprocal; no express patent grant
- [MPLNC-1.0](https://github.com/PerryLink/mplnc) - MPL-2.0-derived, file-level reciprocal
- [LGPLNC-1.0](https://github.com/PerryLink/lgplnc) - independently drafted library additional permissions on GPLNC-1.0
- [EUPLNC-1.0](https://github.com/PerryLink/euplnc) - independent EUPL-1.2-inspired reciprocal license
- [BYNC-1.0](https://github.com/PerryLink/bync) - attribution-style, non-copyleft license with No-Claude terms, adapted from CC BY 4.0
- [MITNC-1.0](https://github.com/the-shop/mitnc) and
  [Apache 2.0-NC](https://github.com/try-works/apachenc) - permissive
  No-Claude licenses.

## License

The original contents of this repository (this README and PerryLink's modifications to the license text) are made available under the license named at the top of this file unless otherwise noted. Third-party texts - including the MITNC-1.0 text in NOTICE and any incorporated base license - remain under their own notices and are not relicensed by this statement. Include the license files and NOTICE when you distribute the work.
