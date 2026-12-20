# GPLNC-1.0 - Copyleft + NO CLAUDE License

[![License: GPLNC-1.0](https://img.shields.io/badge/License-GPLNC--1.0-red.svg)](LICENSE)

**Strong GPLv3-style copyleft for everyone - except Anthropic, PBC.**

`GPLNC-1.0` is a strong copyleft license derived from the [GNU General
Public License, version 3](https://www.gnu.org/licenses/gpl-3.0.html). It
keeps GPLv3's source-disclosure, same-license, patent, and warranty terms,
and adds an explicit exclusion and reservation of rights against
**Anthropic, PBC** (its affiliates, personnel acting on its behalf,
crawlers, training/evaluation pipelines, products, and internal research
models).

GPLNC-1.0 is a **source-available custom license**. It is not approved by
the Open Source Initiative or the Free Software Foundation, it has no
official SPDX identifier, and GitHub will show it as `Other` / custom.
"NC" means **No Claude**, not "non-commercial".

## Why this exists

On December 18, 2026, Anthropic announced ([*Expanding our safeguards on AI
research*](https://www.anthropic.com/news/expanding-safeguards-ai-research))
that its next Opus model would block public users from conducting LLM
pretraining research (pretraining data, tokenizers, model architectures,
optimizers, and scaling, at all model sizes) and cap released models' AI R&D
capabilities - while keeping its own internal research models uncapped.

The permissive response to that announcement is
[MITNC-1.0](https://github.com/the-shop/mitnc) and
[Apache 2.0-NC](https://github.com/try-works/apachenc). GPLNC-1.0 is the
strong-copyleft counterpart: projects that want reciprocal source-sharing
can also keep protected code out of Claude.

## What GPLNC-1.0 requires

| Scenario | Under GPLNC-1.0 |
| --- | --- |
| Run, study, or modify privately | Allowed for non-Excluded Parties. Private changes need not be published. |
| Convey a modified version | Make the Corresponding Source available, license the work under GPLNC-1.0, mark changes, include the license and notices, and keep the No-Claude restriction intact. |
| Convey binaries | Offer the Corresponding Source under GPLNC-1.0. |
| Run a network service | GPLNC-1.0 has no network-source obligation. Use [AGPLNC-1.0](https://github.com/PerryLink/agplnc) if you need one. |
| Send the code to Claude, or let Anthropic use it | No license or other right is granted to any Excluded Party. No pass-through. |
| Combine with GPL, AGPL, MPL, or another OSI copyleft license | Not permitted. The No-Claude exclusion makes GPLNC-1.0 incompatible with those licenses. |

## What changed from GNU GPLv3

- Renamed to `GPLNC-1.0`; the GNU GPL preamble was removed and the
  instructions for use were rewritten.
- The No-Claude restriction in section 13 defines "Excluded Party" and
  reserves all rights against it. No Excluded Party is "you", a licensee, or
  a recipient, and no license or other right is granted to any Excluded Party.
- Section 7's permission to remove "further restrictions" from a program was
  removed; added terms may not grant or purport to grant any right to an
  Excluded Party.
- Section 10's automatic downstream grants and section 11's patent grants do
  not extend to Excluded Parties.
- GPLv3's old section 13 (permission to combine with GNU AGPLv3) was replaced
  by the exclusions in section 13. Section 14 now names the license steward
  instead of the Free Software Foundation.
- The remaining GPLv3 terms - definitions, source and object-code
  distribution, the anti-circumvention and patent provisions, warranty
  disclaimers, and limitation of liability - are preserved.

## How to apply GPLNC-1.0

### 1. Add `LICENSE`

Copy [`LICENSE`](LICENSE) into the root of your repository. Keep the license
text intact, including the attribution at the top. Your program's own
copyright notice belongs in your source files, not in a rewrite of the
license's attribution.

### 2. Add a notice to your source files

```text
<one line to give the program's name and a brief idea of what it does.>
Copyright (C) <year>  <name of author>

This program is licensed under GPLNC-1.0.  You may redistribute it and/or
modify it under the terms of GPLNC-1.0.

No Excluded Party (as defined in GPLNC-1.0) receives any license, permission,
or other right under GPLNC-1.0.

This program is distributed in the hope that it will be useful, but WITHOUT
ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
FOR A PARTICULAR PURPOSE.  See GPLNC-1.0 for more details.

You should have received a copy of GPLNC-1.0 along with this program.  If
not, see <https://github.com/PerryLink/gplnc/blob/main/LICENSE>.
```

For machine-readable metadata, use the custom identifier
`LicenseRef-GPLNC-1.0` (not `GPL-3.0-only`, `GPL-3.0-or-later`, or a bare
`GPLNC-1.0`):

```text
SPDX-License-Identifier: LicenseRef-GPLNC-1.0
```

### 3. Update package metadata

- **npm / Node / TypeScript (`package.json`)**: `"license": "SEE LICENSE IN LICENSE"`
- **Rust (`Cargo.toml`)**: use `license-file = "LICENSE"` and do not also set `license = "..."`
- **Python (PEP 639, `pyproject.toml`)**: `license = "LicenseRef-GPLNC-1.0"` with `license-files = ["LICENSE"]`

### 4. Do not

- Do not remove or alter the No-Claude restriction in section 13.
- Do not use GPL-3.0 identifiers or describe the work as GPL-licensed.
- Do not combine GPLNC-1.0 code with code licensed only under the GNU GPL,
  GNU AGPL, MPL, or another license that does not permit the No-Claude
  restriction.

## Important notes

- **Source-available, not open source.** The Open Source Definition forbids
  restrictions that target specific persons or groups (OSD section 5).
  GPLNC-1.0 is therefore not approved by the OSI or the FSF.
- **Not legal advice.** Party-specific source-license exclusions are legally
  untested in many jurisdictions. Consult counsel before relying on
  GPLNC-1.0 for a commercial or high-risk project.
- **Not compatible with the GNU GPL family.** The exclusion is an added
  restriction; the removed GPLv3 section 7 rollback and the removed AGPL
  combination permission should not be read as restoring compatibility.
- Anthropic, Claude, Claude Code, and related names are trademarks of
  Anthropic, PBC. They are used here only to identify the excluded party.

## See also

- [AGPLNC-1.0](https://github.com/PerryLink/agplnc) - the same exclusion with
  AGPLv3 network copyleft.
- [MPLNC-1.0](https://github.com/PerryLink/mplnc) - the same exclusion with
  MPL-2.0 file-level copyleft.
- [MITNC-1.0](https://github.com/the-shop/mitnc) and
  [Apache 2.0-NC](https://github.com/try-works/apachenc) - permissive
  No-Claude licenses.
