# RFP / Proposal Alchemist

A Claude Skill that turns RFPs, tender documents (şartname), and customer briefs into professional, integrator-perspective proposals - complete with compliance matrix, solution architecture, configuration recommendation, and value proposition.

Built for system integrators working primarily with Turkish public sector and private enterprise customers.

## What it does

You paste in:
- An RFP / tender / şartname (Turkish or English)
- Optional: vendor datasheets, technical specs, prior proposals
- Optional: notes about your differentiation for this specific deal

Claude does:
1. Reads everything end to end
2. Asks you a structured Q&A round (customer context, vendor preference, scope model, differentiators, exclusions, delivery, language)
3. Surfaces every red flag in the RFP (impossible SLAs, single-vendor specs, missing scope, etc.) and gets your call on each
4. Writes a full proposal with these sections:
   - Executive summary (Yönetici Özeti)
   - Customer needs analysis
   - Proposed solution architecture
   - Compliance matrix (every clause mapped to an answer)
   - Configuration & BOM (no prices)
   - Project plan & timeline
   - Why us (your specified differentiators)
   - Assumptions & exclusions
   - Support & warranty
5. Delivers in both Markdown and Word (.docx) format

## What it does NOT do

- No pricing, no totals, no margin math
- No legal contract drafting (KVKK, liability clauses, sözleşme hükümleri)
- No invented references or fake case studies
- No reproduction of vendor copyrighted material
- No proposals for vendors outside the RFP scope

## Vendor expertise

**Default supported (storage + server):**
- Storage: IBM (FlashSystem), HPE (Alletra, Primera, MSA), Dell (PowerStore, PowerMax, Unity XT, ME), Huawei (OceanStor Dorado), Lenovo (DM/DG/DE)
- Servers: Dell PowerEdge, Lenovo ThinkSystem, HPE ProLiant, IBM Power

**Offered when the RFP requires it:**
- Networking: Cisco, Aruba, Huawei, HPE
- Virtualization: VMware vSphere, Nutanix AHV, Hyper-V
- Backup: Veeam, Commvault, IBM Storage Protect, Dell PowerProtect
- Tape libraries: IBM TS-series, HPE StoreEver, Quantum
- Security: Kaspersky and others as required

## How to install

### Option 1: Manual install on Claude.ai

1. Download the contents of this repository
2. Compress the `rfp-proposal-alchemist/` folder into a `.zip` or `.skill` file
3. Upload it to Claude.ai under Settings → Capabilities → Skills

### Option 2: Use directly in Claude Code

1. Clone this repository:
   ```bash
   git clone https://github.com/[username]/rfp-proposal-alchemist.git
   ```
2. Place the `rfp-proposal-alchemist/` folder in your skills directory
3. Claude Code will pick it up on next session

## Usage examples

**Basic trigger:**
> "Şu şartnameyi inceleyip teklif metni hazırlar mısın?"

**With vendor preference:**
> "Bu RFP'ye IBM Storage tabanlı bir teklif hazırla."

**With multiple documents:**
> "İhale dokümanını ve mevcut sistemin envanter raporunu inceleyip teklif yaz."

**English mode:**
> "Generate a bilingual proposal response for this RFP."

## Repository structure

```
rfp-proposal-alchemist/
├── SKILL.md                              Main skill instructions and workflow
├── references/
│   ├── compliance-matrix-format.md       Exact matrix format with examples
│   ├── vendor-knowledge.md               Storage + server vendor families and gotchas
│   ├── proposal-structure.md             Section-by-section proposal guide
│   └── red-flags.md                      RFP risk patterns to flag
├── assets/
│   ├── proposal-template.md              Markdown skeleton for full proposals
│   └── compliance-matrix-template.md     Empty compliance matrix
├── README.md                             This file
├── LICENSE                               MIT
└── CHANGELOG.md                          Version history
```

## Writing style rules (built into the skill)

- No em dashes (-) anywhere
- No inverted (devrik) Turkish sentences
- No marketing fluff ("sektör lideri", "devrim niteliğinde", "kusursuz")
- Direct claims tied to product specs, not adjectives
- Government-formal Turkish where required, modern Turkish elsewhere
- Active voice over passive

## Customizing for your company

Before using this skill in production, you should:

1. **Add your company info** to `assets/proposal-template.md` (header, contact details, footer)
2. **Build your differentiation bank** - extend the skill with a Notion-backed reference projects database (planned for v2)
3. **Tune vendor preferences** in `references/vendor-knowledge.md` based on your actual partnerships

## Roadmap

- [ ] **v1.0** - Core RFP-to-proposal workflow with Q&A round (current)
- [ ] **v1.1** - Reference projects integration (Notion-backed case study bank)
- [ ] **v1.2** - Vendor partnership tier auto-detection from input documents
- [ ] **v1.3** - Multi-RFP comparison mode (when you bid on similar tenders)
- [ ] **v2.0** - Proposal-to-contract handoff helper (post-award workflow)

## Contributing

Issues and pull requests welcome. Areas where help is appreciated:

- Additional vendor coverage (especially networking and security families)
- More compliance matrix examples from real public sector RFPs
- Translation of references into other languages

## License

MIT - see LICENSE file.

## Author

Built by [Mehmet] - IT integrator and entrepreneur, 20+ years across systems engineering, technical training (VMware, Veeam, Microsoft, Kaspersky, HPE, IBM), and storage architecture.

Currently Technical Director at ESH Bilişim and Lead Technical Architect at Siaflex.

## Acknowledgements

Built using the [Anthropic Skills](https://docs.claude.com/) framework. Thanks to the integrator community whose RFP war stories shaped the red flag detection logic.
