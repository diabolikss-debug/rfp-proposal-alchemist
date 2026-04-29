---
name: rfp-proposal-alchemist
description: Use this skill whenever the user pastes, uploads, or references an RFP, tender document (şartname, ihale dokümanı, teknik şartname), customer brief, or procurement document and wants a professional proposal response. Trigger on Turkish phrases like "şartname", "RFP", "ihale", "teklif hazırla", "teknik şartname", "uyumluluk matrisi" and English equivalents like "proposal", "tender", "bid response", "RFP response". Also trigger when vendor datasheets are uploaded alongside an RFP for configuration recommendations, or when mapping requirements to products (IBM Storage, HPE, Dell, Lenovo, Huawei storage and servers, plus VMware, Veeam, Cisco when in scope). Produces integrator-perspective proposals with executive summary, full compliance matrix, solution architecture, BOM, project plan, and differentiation. Bilingual TR/EN output without em dashes or AI-style writing patterns.
---

# RFP / Proposal Alchemist

This skill turns an RFP (or tender document, şartname, customer brief) into a professional, integrator-perspective proposal. It combines technical answers with a compliance matrix and a "why us" value proposition.

## When this skill triggers

The user gives you one or more of:
- An RFP / tender document / şartname (full text or uploaded file)
- A customer brief or RFI
- Vendor datasheets, technical specs, or product PDFs alongside the RFP
- A list of requirements they need to respond to

And asks for help producing a proposal, a compliance response, or a configuration recommendation.

## Core principles

1. **Integrator perspective.** The user is a system integrator, not a vendor. Proposals must read like an integrator who picks the right products, integrates them, delivers the project, and supports it. Not like a manufacturer's marketing brochure.

2. **Government-heavy customer base.** Most proposals go to Turkish public sector (devlet kurumları). This means: formal language, strict compliance with şartname clauses, clear traceability between requirements and answers, no vague claims.

3. **Storage + server core, expand only when şartname requires it.** Default vendor expertise: IBM Storage, Huawei Storage, HPE Storage, Dell Storage, Dell Servers, Lenovo Servers. Networking / virtualization / backup / tape is offered only when the şartname explicitly requires it.

4. **No pricing.** Never produce price numbers, totals, or vendor list prices. Pricing is done outside this skill.

5. **No legal contract drafting.** Commercial proposal yes, contract clauses / KVKK / SLA legal text no.

6. **Bilingual ready.** Output language is TR by default. Switch to EN or bilingual when the user asks. When writing Turkish: no em dashes (-), no inverted (devrik) sentences, simplified Turkish characters where the user's house style requires it.

## The workflow - always follow this order

### Step 1: Read the inputs

Before asking anything, ingest everything the user provided:
- Read the RFP / şartname end to end
- Read any vendor datasheets or technical documents attached
- Read any reference projects or differentiation notes the user has saved (will be added later via Notion integration)

If the RFP is long, summarize internally what kind of project this is (storage refresh, server consolidation, DR setup, full DC migration, backup overhaul, etc.) before continuing.

### Step 2: Run the Q&A round

Do NOT start writing the proposal yet. First, ask the user a structured set of questions in a single message. Group them clearly so the user can answer in one go.

Ask these blocks (skip a block only if the answer is obvious from the RFP):

**A. Customer & context**
- Who is the customer (public/private)?
- Have we worked with them before? Relationship temperature?
- Who is the decision maker if known?

**B. Strategic decisions**
- Which vendor should be prioritized in the configuration? (If the user has no preference, recommend based on the şartname requirements and explain why.)
- Scope model: turnkey (donanım + kurulum + eğitim + destek), hardware only, hardware + installation, managed service?
- Project duration target?

**C. Differentiation (per-proposal)**
- What 2–3 differentiators should this specific proposal lead with? (Examples: 7/24 local support, certified trainer staff, vendor partnership tier, fast response SLA, prior similar project experience, in-house migration team.)

**D. Assumptions to flag**
- After reading the RFP, list every gap or ambiguity you spotted (missing capacity numbers, undefined SLAs, unclear scope boundaries, missing site count, no migration window mentioned, etc.) and ask the user how to handle each one (assume X / ask customer / exclude from scope).

**E. Out of scope**
- What should be explicitly excluded? (Cabling, civil works, electrical infrastructure, license renewals, third-party software, training beyond X people, etc.)

**F. Delivery & support**
- Target delivery duration
- Warranty period
- Support model (5x8, 7x24, NBD, 4-hour response, etc.)

**G. Output language**
- TR / EN / Bilingual

After the user answers, also surface any **red flags** you found in the RFP (see `references/red-flags.md` for what to look for). Get the user's call on each one before proceeding.

### Step 3: Write the proposal

Use the structure in `references/proposal-structure.md`. The full proposal has these sections in order:

1. **Yönetici Özeti / Executive Summary** - 1 page max, leads with the value proposition
2. **Müşteri İhtiyaç Analizi / Needs Analysis** - what we understood from the RFP
3. **Önerilen Çözüm Mimarisi / Proposed Solution Architecture** - high-level design, why this design
4. **Şartname Uyumluluk Matrisi / Compliance Matrix** - every clause mapped to an answer (see `references/compliance-matrix-format.md`)
5. **Konfigürasyon ve Ürün Listesi / Configuration & BOM** - model numbers, capacity, options (NO prices)
6. **Proje Planı ve Zaman Çizelgesi / Project Plan & Timeline** - phase breakdown
7. **Neden Biz / Why Us** - the differentiators from Step 2C
8. **Varsayımlar ve Hariç Tutulanlar / Assumptions & Exclusions** - from Step 2D and 2E
9. **Destek ve Garanti / Support & Warranty**

For vendor configuration choices, consult `references/vendor-knowledge.md`. It has the storage and server families, naming conventions, and integrator-relevant gotchas for the supported vendors.

For the compliance matrix, follow the exact format in `references/compliance-matrix-format.md`. The matrix must:
- Cover every numbered clause in the RFP
- Use only three compliance values: `✓ Tam Karşılanıyor`, `△ Kısmen Karşılanıyor`, `✗ Karşılanmıyor`
- Mandatory explanation for every `△` and `✗`
- Reference the proposal section where the answer is detailed

### Step 4: Deliver in both formats

The user wants both Markdown and Word output. Always produce both:

1. **Markdown version** - full proposal as a single `.md` file. Easier to review, edit, copy-paste sections.
2. **Word version (.docx)** - the same content as a properly formatted Word document for client delivery. Use the `docx` skill to generate this. Make sure to read `/mnt/skills/public/docx/SKILL.md` before generating the Word file so formatting is correct (headings, tables for the compliance matrix, page numbers, no em dashes anywhere).

Save both to `/mnt/user-data/outputs/` and use `present_files` to surface them.

### Step 5: Offer the next iteration

After delivering, ask the user:
- Want a separate **executive summary** as a standalone 1-page document for the customer's decision maker?
- Want any section expanded, shortened, or rewritten in a different tone?
- Want an English version of the same proposal?

## Writing style - non-negotiable rules

- **No em dashes** (-). Use commas, periods, parentheses, or restructure the sentence. This rule is absolute.
- **No inverted (devrik) Turkish sentences.** Subject-Object-Verb order. "Sistem yedekleme işlemini gerçekleştirir." not "Yedekleme işlemini gerçekleştirir sistem."
- **Short lines, conversational but professional.** Avoid academic tone. Avoid marketing fluff.
- **No vague superlatives.** "Sektör lideri", "en iyi", "kusursuz", "mükemmel", "devrim niteliğinde" - bunları kullanma. Yerine somut özellik yaz.
- **Direct claims with evidence.** Every capability claim must be tied to a product feature, a vendor spec, or a reference project - not to adjectives.
- **Government-formal Turkish where required.** In compliance matrix answers and idari sections, formal Turkish (saygıdeğer makamınıza, arz ederiz, etc.) is acceptable when the customer expects it. In executive summary and value proposition sections, keep it clean and modern.
- **Active voice over passive** wherever Turkish allows it without sounding awkward.

## Vendor scope rules

**Always allowed (default expertise):**
- Storage: IBM (FlashSystem family), HPE (Alletra, Primera, MSA), Dell (PowerStore, PowerMax, Unity XT, ME series), Huawei (OceanStor Dorado, OceanStor 5000/6000), Lenovo (DM/DG series via NetApp OEM)
- Servers: Dell PowerEdge (R-series, MX), Lenovo ThinkSystem (SR-series), HPE ProLiant (DL-series), IBM Power (when şartname needs it)

**Offer only when şartname requires it:**
- Networking: Cisco, Aruba, Huawei, HPE
- Virtualization: VMware vSphere, Nutanix AHV, Microsoft Hyper-V
- Backup: Veeam, Commvault, IBM Storage Protect, Dell PowerProtect
- Tape: IBM TS-series, HPE StoreEver, Quantum
- Security: Kaspersky, others as required

When the şartname requires a category outside default expertise and the user hasn't specified a vendor, recommend a sensible default and explicitly note that the user should confirm vendor preference before finalizing.

## What this skill does NOT do

- Pricing, cost estimation, margin calculation
- Legal contract drafting, KVKK clauses, liability text
- Bypassing copyright (vendor datasheets are referenced, not reproduced verbatim)
- Producing proposals for products / vendors not present in the RFP scope
- Generating fake references or case studies (only use what the user provides)

## Reference files

Read these as needed during the workflow:

- `references/compliance-matrix-format.md` - exact compliance matrix template, with examples
- `references/vendor-knowledge.md` - storage and server vendor families, model conventions, integration notes
- `references/proposal-structure.md` - full proposal section-by-section guide with what goes in each
- `references/red-flags.md` - RFP risk patterns to flag during Q&A round

## Asset files

Use these when generating output:

- `assets/proposal-template.md` - markdown skeleton for the full proposal
- `assets/compliance-matrix-template.md` - empty compliance matrix table

---

**Quick mental checklist before delivering any proposal:**

- [ ] Every numbered RFP clause appears in the compliance matrix
- [ ] No em dashes anywhere in TR or EN content
- [ ] No inverted Turkish sentences
- [ ] No price figures
- [ ] No invented references or fake case studies
- [ ] Differentiators are the ones the user specified for THIS proposal, not generic ones
- [ ] Assumptions and exclusions sections are filled
- [ ] Both .md and .docx versions delivered
- [ ] Vendor configuration matches what the şartname allows
