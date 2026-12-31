# AI-Assisted Chip Design on AWS, from Specification to Silicon and Smart Manufacturing: EDA, Verification, Tape-Out and Yield Architecture

**Author:** Huang Pan

Version 1.41 | Last updated: 31 December 2026 | Status: draft for architecture review | Facts checked: 26 December 2026; MAC array, post tape-out, RTL drafting, manufacturing, chip-size, support-pricing, greenfield and manufacturing-cost content 28 December 2026; respin-cost content, shuttle prices, AWS pricing and billing sources, desktop login and dashboard services 29 December 2026; MES analytics 31 December 2026 | Reference Region: US West (Oregon), us-west-2

> **Legal disclaimer**
>
> This document is for general information and planning only. It is not legal, export-control, financial or other professional advice, and it is not an offer, warranty or commitment. It is provided "as is", without warranties of any kind, express or implied, including accuracy, completeness and fitness for a particular purpose.
>
> This document uses only publicly available data. Planning assumptions and estimates that do not come from a public source are the author's own and are labeled [A] or [E].
>
> Figures marked [A], [E] or [V] are assumptions, estimates or vendor claims. They are not measured results or guarantees. Prices, product features, availability, schedules and license terms can change. Confirm them with the vendor, foundry or AWS before relying on them.
>
> Readers are responsible for their own decisions and for complying with their license agreements, NDAs, PDK terms, and export-control and data-protection laws. Seek qualified legal counsel on those matters. To the extent permitted by law, the author accepts no liability for loss arising from use of this document.
>
> This document is not sponsored, endorsed or approved by AWS, Synopsys, Cadence, Siemens or any other company named. Product names and trademarks belong to their respective owners.

This is a design document only. No EDA tool, simulation or design flow was run, and nothing here is a tool result.

How numbers are labeled:

| Tag | Meaning |
|---|---|
| [A] | Assumption: a planning input or a proposed setting. Replace it with customer data. |
| [E] | Estimate: arithmetic or engineering judgment built on [A] and [V] inputs. |
| [V] | Vendor-claimed: published by the vendor, provider or study author named in the link. Not independently tested. AWS list prices and quotas are [V]. |

Where a table header carries a tag, it applies to every number in that table or column. Version numbers, dates, port numbers and product names are identifiers and are not tagged.

## Table of contents

- [1. Executive summary](#1-executive-summary)
  - [Goals and scope](#goals-and-scope)
  - [Key numbers](#key-numbers)
  - [Key decisions](#key-decisions)
  - [Top risks](#top-risks)
- [2. Requirements and assumptions](#2-requirements-and-assumptions)
  - [2.1 Reference block: 4x4 INT8 MAC array](#21-reference-block-4x4-int8-mac-array)
  - [2.2 Platform sizing case: test chip](#22-platform-sizing-case-test-chip)
  - [2.3 Security and IP constraints](#23-security-and-ip-constraints)
- [3. End-to-end flow overview](#3-end-to-end-flow-overview)
  - [3.1 Flow diagram](#31-flow-diagram)
  - [3.2 Stage table](#32-stage-table)
  - [3.3 Progress metrics by stage](#33-progress-metrics-by-stage)
  - [3.4 Post tape-out: steps and timeline to silicon](#34-post-tape-out-steps-and-timeline-to-silicon)
- [4. Stage-to-tool mapping](#4-stage-to-tool-mapping)
- [5. Stage-to-AWS mapping](#5-stage-to-aws-mapping)
  - [5.1 Compute scaling order by stage](#51-compute-scaling-order-by-stage)
  - [5.2 Summary: AWS services used for EDA](#52-summary-aws-services-used-for-eda)
- [6. Deployment options: burst, hybrid and full cloud](#6-deployment-options-burst-hybrid-and-full-cloud)
  - [6.1 Options compared](#61-options-compared)
  - [6.2 Data-movement rules](#62-data-movement-rules)
  - [6.3 Recommendation](#63-recommendation)
- [7. Reference architecture on AWS](#7-reference-architecture-on-aws)
  - [7.1 Topology](#71-topology)
  - [7.2 Data flow](#72-data-flow)
  - [7.3 Scheduling](#73-scheduling)
  - [7.4 Storage](#74-storage)
  - [7.5 Remote desktops](#75-remote-desktops)
- [8. Greenfield build on AWS](#8-greenfield-build-on-aws)
  - [8.1 What changes without a data center](#81-what-changes-without-a-data-center)
  - [8.2 Decisions to get right first](#82-decisions-to-get-right-first)
  - [8.3 Build order](#83-build-order)
  - [8.4 Quotas to request in week 1](#84-quotas-to-request-in-week-1)
  - [8.5 Acceptance checks](#85-acceptance-checks)
  - [8.6 Cost ramp](#86-cost-ramp)
  - [8.7 When to add more](#87-when-to-add-more)
- [9. Migration plan for an existing on-premises team](#9-migration-plan-for-an-existing-on-premises-team)
  - [9.1 Progress metrics by migration phase](#91-progress-metrics-by-migration-phase)
  - [9.2 Customer success scorecard](#92-customer-success-scorecard)
  - [9.3 Review rhythm](#93-review-rhythm)
- [10. AI-assist architecture](#10-ai-assist-architecture)
  - [10.1 AI layer](#101-ai-layer)
  - [10.2 RAG assistant](#102-rag-assistant)
  - [10.3 Log-triage and verification agent](#103-log-triage-and-verification-agent)
  - [10.4 LLM-assisted RTL and testbench drafting](#104-llm-assisted-rtl-and-testbench-drafting)
  - [10.5 Guardrails and IP-leakage controls](#105-guardrails-and-ip-leakage-controls)
  - [10.6 Evaluation framework](#106-evaluation-framework)
  - [10.7 Bedrock versus SageMaker AI](#107-bedrock-versus-sagemaker-ai)
  - [10.8 Where vendor AI fits](#108-where-vendor-ai-fits)
- [11. Cost model for chip design](#11-cost-model-for-chip-design)
  - [11.1 Basis](#111-basis)
  - [11.2 Compute](#112-compute)
  - [11.3 Monthly platform cost](#113-monthly-platform-cost)
  - [11.4 Sensitivity](#114-sensitivity)
  - [11.5 Respin and delay cost](#115-respin-and-delay-cost)
- [12. Optional smart-manufacturing extension](#12-optional-smart-manufacturing-extension)
  - [12.1 Scope and fit](#121-scope-and-fit)
  - [12.2 Architecture](#122-architecture)
  - [12.3 Use case: industrial protocols](#123-use-case-industrial-protocols)
  - [12.4 Use case: edge computing](#124-use-case-edge-computing)
  - [12.5 Use case: MES integration](#125-use-case-mes-integration)
  - [12.6 Shared data foundation](#126-shared-data-foundation)
  - [12.7 Use case: advanced manufacturing optimization](#127-use-case-advanced-manufacturing-optimization)
  - [12.8 Use case: digital twin](#128-use-case-digital-twin)
  - [12.9 Use case: computer vision for defect detection](#129-use-case-computer-vision-for-defect-detection)
  - [12.10 Metrics](#1210-metrics)
  - [12.11 Rollout](#1211-rollout)
  - [12.12 AWS services used in this section](#1212-aws-services-used-in-this-section)
- [13. Cost model for smart manufacturing](#13-cost-model-for-smart-manufacturing)
  - [13.1 Basis and sizing](#131-basis-and-sizing)
  - [13.2 Monthly AWS cost](#132-monthly-aws-cost)
  - [13.3 Cost by use case](#133-cost-by-use-case)
  - [13.4 One-time costs outside AWS](#134-one-time-costs-outside-aws)
  - [13.5 Cost through the rollout](#135-cost-through-the-rollout)
  - [13.6 What moves the cost](#136-what-moves-the-cost)
  - [13.7 Budget and value check](#137-budget-and-value-check)
- [14. Risks, open questions and confirmations](#14-risks-open-questions-and-confirmations)
- [15. Summary](#15-summary)
  - [15.1 Conclusions by topic](#151-conclusions-by-topic)
  - [15.2 Key numbers](#152-key-numbers)
  - [15.3 Priorities, in order](#153-priorities-in-order)
  - [15.4 Roadmap](#154-roadmap)
  - [15.5 Decision needed now](#155-decision-needed-now)
- [16. Appendices](#16-appendices)
  - [Appendix A. Glossary](#appendix-a-glossary)
  - [Appendix B. Tool-to-AWS matrix](#appendix-b-tool-to-aws-matrix)
  - [Appendix C. Sample Slurm partition design](#appendix-c-sample-slurm-partition-design)
  - [Appendix D. Terraform module outline](#appendix-d-terraform-module-outline)
  - [Appendix E. AWS services summary](#appendix-e-aws-services-summary)
  - [Appendix F. Reference links](#appendix-f-reference-links)

## 1. Executive summary

### Goals and scope

This spec is a starting point for a general discussion about EDA and related architectures deployed on AWS services. Many of its numbers and facts still need to be verified before anyone relies on them.

The main justification for the platform is to front-load verification and place-and-route work on high-performance computing (HPC). Finding problems before tape-out helps avoid costly chip respins and the opportunity cost of a delayed chip (sections 3.4 and 11.5).

The goal is to give a fabless team one governed platform for specification through GDSII/OASIS handoff, with commercial tools from Synopsys, Cadence and Siemens EDA running on AWS. In scope: compute, storage, licensing, hybrid connectivity, security, cost, greenfield build (section 8), migration (section 9), AI assistance, the steps from tape-out to working silicon (section 3.4), and an optional smart-manufacturing extension for test, assembly or fab sites (section 12). Out of scope: 3D-IC design (stacked dies and chiplets on an interposer), running the flow, choosing a foundry, negotiating prices, and post-silicon software.

The running example is a 4x4 INT8 MAC array. It is far too small to justify this platform by itself, so the platform is sized for a mid-size team building a larger test chip that contains the array (section 2.2).

### Key numbers

AWS figures include support. Section 15.2 has the full list.

| Item | Figure |
|---|---|
| AWS, steady month | $68,984 [E], against a $75,000 budget [A] |
| AWS, tape-out month | $87,729 [E], against a $125,000 ceiling [A] |
| EDA licenses | $375,000 a month, placeholder [A] |
| Project start to tape-out | About 52 weeks [A] |
| Tape-out to packaged first silicon | About 19 weeks [E] |
| One respin of the test chip on a shared shuttle, direct cost | About $3.3 million to $7.6 million [E] |
| One respin with a dedicated mask set, direct cost | About $4.0 million for a metal fix or $9.9 million for a full respin [E] |

### Key decisions

D11 carries the main justification for the platform. The other decisions make it possible at a controlled cost and risk.

| # | Decision | Why |
|---|---|---|
| D1 | Cloud-primary hybrid: burst front-end regressions first, then move whole projects at tape-out boundaries | Regressions are parallel and restartable. Splitting a live place-and-route database across a WAN is not a good trade. A company with no data center starts fully in AWS instead (section 8). |
| D2 | AWS Parallel Computing Service (PCS) with Slurm for new work; keep IBM LSF where License Scheduler policies are already embedded | PCS removes controller operations. LSF has native FlexNet-aware license sharing, which Slurm lacks. |
| D3 | FSx for NetApp ONTAP holds golden data and tools; FSx for Lustre is disposable scratch; S3 is the archive | Each phase has a different I/O shape (section 7.2). |
| D4 | Size for licenses first, cores second | In the baseline model, licenses are about 84% of monthly run cost [E]. Idle licenses cost more than idle servers. |
| D5 | Spot only for short, restartable jobs: simulation, lint, CDC and formal bug hunting. On-Demand for everything else, with capacity reservations for place and route and signoff at peak | A lost multi-day run costs license time and schedule. |
| D6 | Amazon DCV on EC2 for desktops; do not adopt Research and Engineering Studio (RES) | RES has been [closed to new adoption since 29 September 2026 and support ends 30 September 2027](https://docs.aws.amazon.com/res/latest/ug/res-end-of-support.html). |
| D7 | AI agents may propose and launch approved job templates; they never waive a check, merge code or release a tape-out | Deterministic tools and named engineers stay the authority. |
| D8 | Bedrock Knowledge Bases plus Bedrock AgentCore, with zero-retention mode enforced by policy | Keeps prompts containing IP out of durable service storage. Not every model will be available in this mode. |
| D9 | Plan for one silicon fix after first silicon, and keep the design environment frozen until silicon validation is complete, or until production release if the chip becomes a product | Only [5% of surveyed IC/ASIC projects reported first-silicon success in 2026](https://blogs.sw.siemens.com/verificationhorizons/2026/09/08/the-2026-functional-verification-study/). A test chip on a shuttle needs a new shuttle run for any fix. For a product with its own masks, one metal fix moves production release from about week 35 to week 53 after tape-out [E]. |
| D10 | Draft RTL with a Bedrock model by default, and trial one EDA vendor RTL agent beside it | Keeps model choice, access and logs in our AWS account, and avoids tying drafting to one vendor. Every draft passes the automatic checks in section 10.4 and a two-person review. |
| D11 | Front-load verification and place and route: run more simulation before RTL freeze, and start trial place and route on early netlists | Problems found before tape-out are cheaper to fix than a respin (section 11.5). Trial runs use one-way snapshots, so they can start before production place and route moves to AWS (section 9). |

### Top risks

| Risk | Why it matters | First action |
|---|---|---|
| License terms do not allow cloud, WAN or multi-site use | It can block the program regardless of architecture. Siemens' published terms, for example, define a ["Site" as a single physical customer location](https://assets.ctfassets.net/17si5cpawjzf/1uji2gUS1mIWqS6QYdwWQL/f454b9b1f6279c5c43fcf22dd82663df/EDA_ST_V1.6_2025.06.18_EN.pdf). | Written confirmation from each vendor before the pilot |
| Foundry has not approved the environment for PDK data | PDK use is governed by NDA | Foundry security review in days 0-30 |
| US export controls on ECAD software changed on 15 December 2026 | [A worldwide license requirement now covers ECAD software for backside power delivery, ECCN 3D007](https://www.federalregister.gov/documents/2026/12/15/2026-25447/implementation-of-certain-controls-on-critical-quantum-and-semiconductor-technologies). The text does not say how cloud or remote access is treated. A separate [November 2026 remote-access rule](https://www.federalregister.gov/documents/2026/11/19/2026-23529/addressing-remote-access-to-advanced-semiconductors) targets advanced AI chips in data centers, not design software. | Export counsel review by tool, version, user nationality and Region |
| A design bug or late layout problem reaches silicon | For the test chip, a shuttle respin costs about $3.3 million to $7.6 million and delays validated silicon by about 43 weeks [E]. For a product with its own masks, a full respin costs about $9.9 million before the cost of delay and delays release by 31 weeks [E]. | Front-load coverage and trial place and route (D11); track escaped bugs |
| License checkout latency or starvation | More cores do not help when tokens are the limit | Put license servers in the same Region; measure license wait |
| Shared-storage metadata saturation | Simulations slow down while CPUs look busy | Size metadata operations separately from throughput |

## 2. Requirements and assumptions

### 2.1 Reference block: 4x4 INT8 MAC array

#### What it does

The array multiplies two matrices of small whole numbers. This is the main calculation in many AI models: multiply inputs by learned weights, then add up the results. The array does 16 of these steps at once, so a processor does not have to do them one at a time.

#### What it does not do

It is one calculation engine, not a full AI chip. Scaling INT32 totals back to INT8, activation functions and model control happen in software or other blocks [A]. For comparison, Google's first TPU used the same basic idea with [65,536 8-bit MACs in a 256x256 array](https://arxiv.org/pdf/1704.04760) [V], about 4,096 times as many [E]. It kept the weights in place rather than the totals.

#### Block parameters

| Item | Value | Tag |
|---|---|---|
| Function | 16 processing elements, signed INT8 inputs, INT32 saturating accumulators, AXI-Lite control, one functional clock plus one AXI clock | [A] |
| Logic size | 30,000-60,000 NAND2-equivalent gates: about 1,000 per processing element, the rest control, skew registers and bus logic | [E] |
| Memory | 2-4 SRAM macros, 16-32 KB total | [A] |
| Block count | 6 RTL blocks: processing element, array, input skew, buffer control, AXI-Lite registers, top | [A] |
| Regression | 500 tests nightly, 2,000 on weekends, 3 minutes average | [A] |
| Data | 5-20 GB per nightly run with waveforms on failures only; 20-50 GB for all physical iterations kept | [E] |

One property shapes verification. The largest signed INT8 product is (-128) x (-128) = 16,384, so positive saturation needs 131,072 consecutive worst-case MACs [E]. Random tests will almost never reach it. Plan for an accumulator preload in the testbench, a parameterized narrow accumulator, and a formal proof of the saturation logic.

### 2.2 Platform sizing case: test chip

| Requirement | Baseline | Tag |
|---|---|---|
| Team | 45 engineers: 5 architecture, 10 RTL, 16 verification, 8 physical design, 3 DFT, 3 CAD/IT | [A] |
| Design | Test chip: 5-10 million instances in 8 physical blocks. The MAC array sits inside one of these blocks; it is not a block by itself. | [A] |
| On-chip SRAM | 4 MB total, including the MAC array buffers | [A] |
| Transistors | About 260-320 million, excluding SRAM periphery, analog, I/O and filler | [E] |
| Die size | About 12-17 mm2, or roughly 3.5-4.2 mm per side if square | [E] |
| Node class | 16/12 nm FinFET | [A] |
| Fabrication route | Test chip on a multi-project wafer (MPW) shuttle, sharing the mask cost. A dedicated full mask set only for a later product. | [A] |
| Regression | 6,000 simulations nightly, 20,000 each weekend, 15 minutes average | [A] |
| Simulator licenses | 150 concurrent | [A] |
| Signoff | 12 timing corner/mode scenarios, 8 parallel place-and-route runs at peak | [A] |
| Active data | 40 TB project and tools, 24 TB scratch, 250 TB in S3 | [A] |
| AWS budget, steady month | $75,000, including AWS support | [A] |
| AWS budget, peak-month ceiling | $125,000, including AWS support. Applies to tape-out and heavy physical design months. | [A] |
| AWS budget, full year | About $1 million: 9 steady months, 3 heavy months and about 10% contingency (section 11.4) | [A] |
| Licenses | Planned separately from the AWS budget | [A] |
| On-premises footprint | 600 cores, LSF, 150 TB NetApp, one data center, one US team | [A] |
| Recovery targets | Golden data: RPO 1 hour, RTO 4 hours. Scratch: no recovery, regenerate. | [A] |

#### Test chip size estimate

"Test chip" means a complete, standalone chip built to prove the design in silicon. It is not planned for sale. Sections that cover qualification and production release apply only if it later becomes a product.

| Part | Method and inputs [A] | Transistors [E] | Area [E] |
|---|---|---:|---:|
| Logic | 5-10 million instances, 3 NAND2-equivalent gates each, 4 transistors and 0.2 um2 per gate, 70% utilization | 60-120 million | 4.3-8.6 mm2 |
| SRAM | 4 MB = 33.6 million bits, 6 transistors per bit, 0.07 um2 per bit, 50% of macro area is bit cells | 201 million | 4.7 mm2 |
| Top-level routing and spacing | 15% of logic and SRAM area | Not counted | 1.4-2.0 mm2 |
| I/O, clock generation and analog | Fixed allowance | Not counted | 2.0 mm2 |
| **Total** | | **About 260-320 million** | **About 12-17 mm2** |

The bit-cell area comes from a [published 16 nm high-density SRAM](https://ui.adsabs.harvard.edu/abs/2014issc.conf..114C/abstract) [V]. The other inputs are planning assumptions. Replace them with PDK library, memory compiler and I/O data before floorplanning. If the chip needs many I/O pads, the pad ring can set the die size instead.

| Compared with the test chip | MAC array [E] | Share of test chip logic [E] |
|---|---:|---:|
| Gates | 30,000-60,000 | About 0.1-0.4% |
| Instances | 10,000-20,000 | About 0.1-0.4% |
| Logic transistors | 120,000-240,000 | About 0.1-0.4% |

SRAM is the largest swing factor. Each added megabyte adds about 50 million transistors and 1.4 mm2, including top-level overhead [E].

### 2.3 Security and IP constraints

- PDK, third-party IP, customer RTL and tool binaries are separate confidentiality classes with separate access groups.
- No PDK or RTL leaves the approved Region. No public endpoints for design systems.
- Layout exports need two-person approval.
- A mature FinFET node does not settle the export question. Controls attach to what the software is specially designed for: [GAAFET ECAD sits under ECCN 3D006, while backside power sits under 3D007](https://www.legal500.com/intelligence/united-states/international-law/bis-imposes-worldwide-license-requirement-on-critical-quantum-and-semiconductor-technologies). A tool release may carry controlled capability even if the project does not use it. Counsel must confirm the classification of each package.

## 3. End-to-end flow overview

### 3.1 Flow diagram

Colors in every diagram: blue is work or compute, green is stored data, amber is a gate, approval or restricted area, purple is AI, and gray is people, networks, or start and end points.

```mermaid
flowchart TD
  S1["1 Spec and architecture"] --> S2["2 RTL and HLS"]
  S2 --> S3["3 Lint, CDC, RDC"]
  S3 --> S4["4 Functional verification"]
  S3 --> S5["5 Formal property checking"]
  S4 --> G1{"RTL freeze gate<br/>week 30"}
  S5 --> G1
  G1 -->|"not ready"| S2
  G1 -->|"pass"| S6["6 Synthesis and DFT"]
  S4 --> GV{"Verification signoff<br/>week 42"}
  S5 --> GV
  GV -->|"bug: reviewed<br/>RTL fix"| S2
  S6 --> S7["7 Equivalence check"]
  S7 --> S8["8 Place and route<br/>extraction"]
  S8 --> S7B["7 Equivalence check<br/>repeated on layout"]
  S8 --> S9["9 STA, power, IR drop"]
  S8 --> S10["10 DRC, LVS"]
  S2 -..->|"early netlists"| TR["Trial synthesis,<br/>place and route"]
  TR -.->|"congestion, timing"| S2
  S7B --> G2{"Tape-out<br/>signoff gate"}
  GV -->|"pass"| G2
  S9 --> G2
  S10 --> G2
  G2 -->|"ECO"| S8
  G2 -->|"RTL bug"| S2
  G2 -->|"clean"| S11["11 Tape-out handoff"]
  classDef work fill:#dbeafe,stroke:#2563eb,color:#111827
  classDef gate fill:#fef3c7,stroke:#b45309,color:#111827
  classDef ext fill:#f3f4f6,stroke:#4b5563,color:#111827
  class S2,S3,S4,S5,S6,S7,S8,S7B,S9,S10,TR work
  class G1,GV,G2 gate
  class S1,S11 ext
```

Verification has two gates, because simulation and formal work continue after RTL freeze. Weeks count from project start.

| Gate | When [A] | Pass criteria (proposed, [A]) | After the gate |
|---|---|---|---|
| RTL freeze | End of week 30 | All features coded; stage 3 exit criteria met; at least 90% of planned functional coverage; 0 open severity-1 bugs; planned proofs for saturation and control logic complete or bounded with a reason | Only reviewed bug fixes change the RTL. Each fix reruns lint, the affected tests and equivalence. |
| Verification signoff | End of week 42 | All stage 4 and stage 5 exit criteria in section 3.2 | Any later RTL change repeats 1 clean full regression before tape-out |

Synthesis and place and route start before RTL freeze, in weeks 17 and 23. Until freeze they are trial runs on early netlists, and their results guide RTL and floorplan changes. Runs used for signoff start from the frozen RTL.

Equivalence is checked again after place and route and after every ECO. Emulation or prototyping runs beside stage 4 and is optional for a block this small.

### 3.2 Stage table

| Stage | Inputs | Outputs | Owner | Estimated duration [A] | Exit criteria (proposed, [A]) |
|---|---|---|---|---:|---|
| 1. Spec and architecture | Product needs, workload traces | Spec, register map, performance model | Architect | 6-10 weeks | Spec reviewed; overflow and rounding behavior defined; open items closed |
| 2. RTL and HLS | Spec, IP | RTL, SDC, UPF if used | RTL lead | 16-24 weeks | Code review done; compiles in all configurations |
| 3. Lint, CDC, RDC | RTL, constraints | Reports, waivers | RTL lead | 18-26 weeks | 0 unwaived errors; each waiver has an owner and reason |
| 4. Functional verification | RTL, verification plan | Regression and coverage database | DV lead | 28-40 weeks | 100% planned functional coverage or signed exclusion; code coverage at least 95%; 0 open severity-1 bugs; 2 clean full regressions |
| 5. Formal properties | RTL, assertions | Proofs, bounded results | Formal lead | 20-30 weeks | All planned properties proven or bounded depth justified |
| 6. Synthesis and DFT | RTL, SDC, libraries | Netlist, scan, patterns | Synthesis and DFT leads | 18-26 weeks | Timing within agreed margin; stuck-at coverage at least 99% |
| 7. Equivalence | RTL and netlists | Equivalence report | Synthesis lead | 24-32 weeks | 0 unexplained non-equivalent points or black boxes |
| 8. Place and route, extraction | Netlist, floorplan, PDK | DEF, GDS/OASIS, SPEF | PD lead | 18-26 weeks | Routed; no opens or shorts; ready for signoff |
| 9. STA, power, IR drop | Netlist, SPEF, activity | Signoff reports | Signoff lead | 14-22 weeks | 0 setup or hold violations in all signoff scenarios; IR and EM within foundry limits |
| 10. DRC and LVS | Layout, rule decks | Results, waivers | PV lead | 16-24 weeks | 0 unwaived violations with the current deck; LVS match |
| 11. Tape-out | Merged layout, signoff package | Encrypted GDSII/OASIS, checksum, manifest | Tape-out manager | 2-3 weeks | Checklist signed by all leads; foundry confirms receipt and checksum |

Durations are planning assumptions for the platform case (45 engineers, 8 physical blocks), not vendor or measured figures. They run from first real work to exit, including reruns and fixes. Stages overlap, so do not add them: the sum of the planning values is 222 weeks, but the plan from project start to tape-out is about 52 weeks, with a range of 44-60 [A]. For the MAC array alone, assume 16-24 weeks from specification to tape-out handoff [A]. The shorter MAC array runs in sections 8.3 and 9 start from finished RTL and a working testbench. Replace these with dates from your last two projects.

### 3.3 Progress metrics by stage

Exit criteria say when a stage is done. These metrics show whether it is on track. All thresholds are proposals [A]; replace them with values from the last two projects. Durations are the planning values from the section 3.2 ranges, and the weeks in brackets count from project start. RTL freeze is at the end of week 30, which leaves 22 weeks to tape-out [A]. Verification and formal continue past freeze and must pass verification signoff, at the end of week 42 (section 3.1). Work in stages 6 to 8 before week 31 is trial work.

| Stage | Estimated duration [A] | Progress measure | Quality or stability measure | Act when [A] |
|---|---|---|---|---|
| 1. Spec and architecture | 8 weeks (weeks 1-8) | Requirements approved and linked to a verification item, % | Spec changes per week after approval | Any requirement has no verification item at RTL start |
| 2. RTL and HLS | 20 weeks (weeks 7-26) | Blocks feature-complete, % of plan | Lines changed per week; build pass rate on main | Build pass rate under 95% for a week |
| 3. Lint, CDC, RDC | 22 weeks (weeks 9-30) | Blocks with 0 unwaived errors, % | Open violations by age; waivers without an owner | Any error open over 10 working days |
| 4. Functional verification | 34 weeks (weeks 9-42) | Verification plan items closed, %; functional and code coverage against the planned curve | Pass rate; new bugs per week; median age of severity-1 bugs | Coverage over 5 points behind plan, or flat for 2 weeks |
| 5. Formal properties | 26 weeks (weeks 13-38), then rerun on fixes | Properties proven or accepted as bounded, % of plan | Inconclusive properties; vacuous proofs | Inconclusive count does not fall for 2 weeks |
| 6. Synthesis and DFT | 22 weeks (weeks 17-38) | Blocks meeting timing margin, %; stuck-at coverage | Area and power against budget; run-to-run timing change | Area or power over 5% above budget |
| 7. Equivalence | 28 weeks (weeks 19-46) | Netlist releases checked, % | Unexplained non-equivalent points and black boxes | Any netlist is released unchecked |
| 8. Place and route, extraction | 22 weeks (weeks 23-44) | Blocks routed, % | Worst and total negative slack; congestion; opens and shorts by iteration | No improvement over 3 iterations |
| 9. STA, power, IR drop | 18 weeks (weeks 31-48) | Signoff scenarios clean, % | Violating endpoints; IR and EM violations; ECO loop time | Violations rise after an ECO |
| 10. DRC and LVS | 20 weeks (weeks 31-50) | Blocks LVS-clean, % | DRC count by rule; waivers awaiting foundry approval | Any new rule class appears within 2 weeks of tape-out |
| 11. Tape-out | 2 weeks (weeks 51-52) | Checklist items signed, % | Database changes after freeze; checksum matches | Any unapproved change after freeze |

For the MAC array, use counts instead of percentages where the total is small: 6 blocks, 20-60 properties and 4 timing scenarios. Track positive and negative accumulator saturation as named plan items, because overall coverage can look healthy while both are missed.

Two rules keep these honest:

- Report progress and quality together. Coverage can rise through exclusions, and violations can fall through waivers, so show exclusion and waiver counts beside them.
- Compare each stage with its planned curve, not only its final target. Forecast the gate date weekly and record how far it moves.

### 3.4 Post tape-out: steps and timeline to silicon

Plan on packaged first silicon about 19 weeks after tape-out, with a range of 16-24 weeks [E]. Production release takes much longer: about week 35 if the first chip is good, or week 53 with one metal fix [E]. The foundry's quoted dates replace these figures once available.

The test chip is not planned for sale, so its plan ends at validation (step P7). Qualification, production release and the dates tied to them apply only if it becomes a product.

**Shuttle or dedicated masks.** The plan puts the test chip on a shared shuttle [A]. That changes three things:

- The tape-out date must match a shuttle date. One broker's 2027 calendar lists [three 12 nm runs and four 16 nm runs](https://europractice-ic.com/schedules-prices-2027/) [V].
- Assume no wafers can be held for a metal fix unless the foundry confirms it [A]. Any fix, even metal-only, then needs a new shuttle run, with parts at about week 62 [E]. That is the full-respin path plus an assumed 8-week wait for the next run [A], based on an average of roughly 8 to 10 weeks between a random date and the next one in that calendar [E].
- A later product needs its own full mask set and new wafers before qualification. The production dates below therefore apply only to a tape-out that already uses dedicated masks.

```mermaid
flowchart TD
  T["Tape-out: week 0"] --> K["P1-P2 Intake and masks<br/>to week 3"]
  K --> F["P3 Wafer fabrication<br/>to week 15"]
  F --> A["P4-P5 Sort, package, test<br/>to week 19"]
  A --> B["P6 Bring-up<br/>to week 23"]
  B --> V["P7 Validation<br/>to week 33"]
  B --> D{"Design fix needed?<br/>Decide by week 29"}
  V -.->|"findings"| D
  D -->|"none expected"| Q["P8 Qualification<br/>12 weeks"]
  D -->|"metal only,<br/>dedicated masks"| M["Finish held wafers<br/>new metal masks<br/>parts at week 41"]
  D -->|"transistor layers,<br/>or any shuttle fix"| R["Redesign, new masks<br/>or shuttle run<br/>parts at week 54,<br/>shuttle week 62"]
  M --> Q
  R --> Q
  V --> P["P9 Production release<br/>week 35 with no fix<br/>week 53 after a metal fix<br/>week 66 after a full respin"]
  Q --> P
  classDef work fill:#dbeafe,stroke:#2563eb,color:#111827
  classDef gate fill:#fef3c7,stroke:#b45309,color:#111827
  classDef ext fill:#f3f4f6,stroke:#4b5563,color:#111827
  class K,F,A,B,V,Q,M,R work
  class D gate
  class T,P ext
```

Weeks in the diagram count from tape-out and show the planning case [E]. A shuttle test chip repeats bring-up and validation after a fix, and skips qualification and production release. Qualification can start during validation if no fix is expected. The fix decision is planned 6 weeks after bring-up ends [A], which is usually before validation finishes.

#### Steps

| Step | What happens | Duration [A] | Owner | Exit criteria (proposed, [A]) |
|---|---|---:|---|---|
| P1. Foundry intake | Foundry checks the database, adds its own structures and prepares mask data. The team reviews the result. | Within P2 | Tape-out manager | Checksum matches; mask view approved in writing |
| P2. Mask making | Masks are written, inspected and repaired. Early layers ship first, so wafers can start before the full set is done. | 2-4 weeks | Foundry | First layers released; hold point agreed |
| P3. Wafer fabrication | Transistors are built, then metal layers. With dedicated masks, some wafers are held before metal for a possible fix. | 11-14 weeks | Foundry, tracked by operations | Wafer electrical tests within limits |
| P4. Wafer sort | Each die is tested on the wafer. Shuttle customers usually receive bare dies, so this test may move to P5. | Within P5 | Test lead | Yield and failure map reviewed |
| P5. Assembly and package test | Dies are cut, packaged and tested | 3-6 weeks, including sort | Assembly house, test lead | Enough good parts for bring-up; every part traceable to wafer and position |
| P6. Bring-up | Power, clocks, reset, debug access, then first functions | 2-6 weeks | Silicon validation lead | Stable power-on; register access; scan and memory tests pass |
| P7. Validation and characterization | Function, speed and power measured across voltage, temperature and process | 8-16 weeks | Silicon validation lead | Specification met with margin; every bug has a fix, a workaround or a signed acceptance |
| P8. Qualification | Reliability stress on parts from several lots | 10-16 weeks | Quality lead | All required stresses passed with 0 failures |
| P9. Release and ramp | Test limits locked, yield improved, volume increased | 12-24 weeks | Product lead | Yield, quality and supply targets met |

## 4. Stage-to-tool mapping

These are options, not a ranking. Foundry-certified versions and customer experience should decide the signoff tools. Confirm the release, OS and foundry certification for each choice.

| Stage | Synopsys | Cadence | Siemens EDA |
|---|---|---|---|
| Spec and architecture | [Platform Architect](https://www.synopsys.com/services/design-services/arm-based-solution.html), [Virtualizer](https://www.synopsys.com/verification/virtual-prototyping/virtualizer.html) | [Helium](https://www.cadence.com/en_US/home/cadence-live/2025/americas/repository.html) virtual and hybrid platforms | [Catapult](https://www.siemens.com/lv-lv/products/ic/catapult-high-level-synthesis/) for C++/SystemC models |
| RTL and HLS | RTL editing and debug with [Verdi](https://www.synopsys.com/blogs/chip-design/rtl-vs-functional-signoff-differences.html). No current ASIC HLS product was confirmed in this review; ask Synopsys. | [Stratus HLS](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/synthesis/stratus-high-level-synthesis.html) | [Catapult HLS](https://www.siemens.com/lv-lv/products/ic/catapult-high-level-synthesis/), [SLEC](https://www.siemens.com/en-gb/products/ic/ic-design/high-level-synthesis-and-verification-platform/) for C-to-RTL checking |
| Lint, CDC/RDC | [VC SpyGlass](https://www.synopsys.com/verification/static-and-formal-verification/vc-spyglass.html) Lint and CDC/RDC | [Jasper Superlint](https://www.cadence.com/en_US/home/tools/system-design-and-verification/formal-and-static-verification/jasper-verification-platform/jaspergold-superlint-app.html), [Jasper CDC/RDC](https://www.cadence.com/en_US/home/tools/system-design-and-verification/formal-and-static-verification/jasper-static-verification-apps.html) | [Questa Lint, Questa CDC](https://www.siemens.com/en-us/products/ic/questa-one/design-solutions/), [Questa RDC](https://www.siemens.com/en-us/products/ic/questa-one/design-solutions/reset-domain-crossing/) |
| Simulation, UVM, coverage | [VCS](https://www.synopsys.com/content/dam/synopsys/verification/white-papers/verification-e2e-low-power-wp.pdf) with [Verdi](https://www.synopsys.com/blogs/chip-design/rtl-vs-functional-signoff-differences.html) | [Xcelium](https://www.cadence.com/en_US/home/tools/system-design-and-verification.html) with [Verisium](https://newsroom.cadence.com/press-releases/press-release-details/2022/Cadence-Revolutionizes-Verification-Productivity-with-the-Verisium-AI-Driven-Verification-Platform-09-13-2022/default.aspx) | [Questa One Sim](https://www.siemens.com/en-us/products/ic/questa-one/simulation/questa-one-sim/) |
| Emulation, prototyping | [ZeBu, HAPS](https://www.synopsys.com/blogs/chip-design/introducing-zebu-200-haps-200.html) | [Palladium Z3, Protium X3](https://www.cadence.com/en_US/home/tools/system-design-and-verification.html) | [Veloce Strato CS, Primo CS, proFPGA CS](https://www.siemens.com/en-us/products/ic/hav/veloce-cs/) |
| Formal property checking | [VC Formal](https://www.synopsys.com/content/dam/synopsys/verification/white-papers/verification-e2e-low-power-wp.pdf) | [Jasper formal apps](https://www.cadence.com/en_US/home/tools/system-design-and-verification/formal-and-static-verification/jasper-core-formal-apps.html) | [Questa One SFV](https://www.siemens.com/en-us/products/ic/questa-one/design-solutions/) |
| Equivalence checking | [Formality](https://www.synopsys.com/implementation-and-signoff/fusion-design-platform.html) | [Conformal](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/conformal-technologies.html) | [FormalPro](https://www.siemens.com/en-us/products/ic/formalpro-equivalence-checking/) for RTL-to-gate; [Questa One SFV RTL Equivalence](https://www.siemens.com/en-us/products/ic/questa-one/dft-verification/) for RTL-to-RTL |
| Synthesis | [Fusion Compiler](https://www.synopsys.com/implementation-and-signoff/rtl-synthesis-test.html) or Design Compiler | [Genus](https://www.cadence.com/en_US/home/explore/what-is-ic-design.html) | [Oasys-RTL](https://www.siemens.com/en-us/products/ic/offerings/) |
| DFT and test | [TestMAX DFT and ATPG](https://www.synopsys.com/ai.html) | [Modus](https://www.cadence.com/en_US/home/explore/what-is-ic-design.html) | [Tessent](https://www.siemens.com/en-us/products/ic/tessent/test/), including Streaming Scan Network |
| Place and route | [Fusion Compiler](https://www.synopsys.com/implementation-and-signoff/rtl-synthesis-test.html), IC Compiler II | [Innovus](https://www.cadence.com/en_US/home/explore/what-is-ic-design.html) | [Aprisa](https://www.siemens.com/en-us/products/ic/offerings/) |
| Extraction | [StarRC](https://www.synopsys.com/glossary/what-is-ic-design.html) | [Quantus](https://www.cadence.com/en_US/home/explore/what-is-ic-design.html) | [Calibre xACT](https://www.siemens.com/en-us/events/u2u-conference/north-america/usability-lab/) |
| STA signoff | [PrimeTime](https://www.synopsys.com/glossary/what-is-ic-design.html) | [Tempus](https://www.cadence.com/en_US/home/explore/what-is-ic-design.html), [Certus](https://www.cadence.com/en_US/home/resources/datasheets/cadence-certus-closure-solution-ds.html) for closure | No signoff STA tool found in the reviewed Siemens portfolio; pair with PrimeTime or Tempus |
| Power, IR drop, EM | [PrimePower](https://www.synopsys.com/glossary/what-is-ic-design.html), [RedHawk-SC](https://www.sec.gov/Archives/edgar/data/883241/000088324125000028/snps-20251031.htm) (Synopsys-owned since the Ansys deal closed in July 2025) | [Joules, Voltus](https://www.cadence.com/en_US/home/explore/what-is-ic-design.html) | [mPower](https://www.siemens.com/en-us/products/ic/offerings/) |
| DRC, LVS | [IC Validator](https://www.synopsys.com/glossary/what-is-ic-design.html) | [Pegasus](https://www.cadence.com/en_US/home/explore/what-is-ic-design.html) | [Calibre nmDRC](https://www.siemens.com/en-us/products/ic/calibre-design/physical-verification/), nmLVS |
| Tape-out handoff | IC Validator for final merge checks and fill | Pegasus, Innovus stream-out | Calibre for final checks and fill |

Practical selection rules:

- Use one vendor's implementation database from synthesis through place and route where possible. Mixing vendors here adds correlation work.
- Use an independent equivalence checker for the final netlist if licenses allow. It reduces shared-mode error.
- For the MAC array, HLS is useful for exploring array size and data width. Hand-written RTL is reasonable for the final block because the structure is regular.
- Emulation is not justified for the MAC array alone. [EC2 F2 instances](https://aws.amazon.com/ec2/instance-types/f2/) can host an FPGA prototype for driver work. F2 does not replace a commercial emulator's debug features.

## 5. Stage-to-AWS mapping

This table turns each stage into an instance, purchase and storage choice. The Slurm partitions named here are defined in Appendix C. Memory ranges are for the platform case.

| Stage | Limiting resource | CPU and memory per job [A] | EC2 choice | Purchase | Storage | Partition | Reasoning |
|---|---|---|---|---|---|---|---|
| Spec, RTL, HLS | Engineer time | 2-8 vCPU, 16-64 GB | M8i desktops; M8azn for HLS | On-Demand, stopped when idle | ONTAP | None for desktops; `interactive` for heavier debug sessions; `impl` for HLS runs | Responsiveness matters more than cost |
| Lint, CDC | Metadata I/O, license | 2-4 vCPU, 8-32 GB | M8a, R8a | Spot | ONTAP source, Lustre work area | `frontend` | Short and restartable |
| Simulation | Licenses, then core speed | 1 vCPU, 4 GB | M8a; M8azn for the slowest tests; R8a for large elaborations | 90% Spot, 10% On-Demand | ONTAP read-only build, local or Lustre run directory | `regress` | Buy throughput per license, not cores |
| GLS and power-aware simulation | Memory, core speed | 1-2 vCPU, 32-64 GB | R8a | On-Demand if over 4 hours | Lustre | `frontend` | Long runs lose more on interruption |
| Emulation, prototype | Hardware | Vendor appliance or 1 FPGA | Vendor-hosted or on-premises; F2 for prototype | Contract or On-Demand | S3 images | `fpga` | Emulators are not an EC2 instance type |
| Formal | Memory, license | 8-32 vCPU, 128-512 GB | R8a; X8i for proofs that run out of memory | On-Demand for proofs; Spot for bug hunting | Local EBS or Lustre | `formal`; `frontend` for bug hunting | State space, not I/O, sets the runtime |
| Synthesis, DFT insertion, ATPG | Core speed, memory | 8-16 vCPU, 64-256 GB | M8azn, R8a | On-Demand | Lustre work, ONTAP results | `impl` | Partly serial, so clock speed pays back |
| Equivalence | Memory | 4-16 vCPU, 64-256 GB | R8a | On-Demand | Lustre | `impl` | Runs in the critical ECO loop |
| Place and route, extraction | Core speed and memory | 16-24 vCPU, 256-768 GB | X8aedz; R8a for smaller blocks | On-Demand with capacity reservation at peak | Lustre plus local NVMe temp | `pnr` | Stateful, long, few licenses |
| STA | Memory, scenario count | 16-32 vCPU, 256-512 GB | R8a | On-Demand | Lustre for SPEF, ONTAP reports | `signoff` | One node per scenario avoids memory contention |
| Power, IR drop | Memory, throughput | 32-64 vCPU, 512-1,024 GB | X8i, R8a | On-Demand | Lustre | `signoff` | Large matrices and activity files |
| DRC, LVS | Core count, throughput, license | 48-256 vCPU distributed, 4-16 GB per vCPU | X8aedz primary; R8a workers | On-Demand | Lustre | `pv` | Scales out; keep all workers in one Availability Zone |
| Tape-out | Control, not compute | 8 vCPU, 64 GB | R8a in the restricted account | On-Demand | ONTAP restricted volume, S3 Object Lock | `tapeout` | Audited and isolated |

Evidence behind the choices:

- [M8azn reaches a 5 GHz maximum CPU frequency](https://aws.amazon.com/about-aws/whats-new/2026/02/aws-m8azn-instances-generally-available/) [V] and is offered in us-east-1, us-west-2, Tokyo and Frankfurt.
- [X8aedz runs up to 5 GHz with 64 to 3,072 GiB of memory and up to 8 TB of local NVMe](https://aws.amazon.com/ec2/instance-types/x8aedz/) [V]. AWS positions it for [back-end EDA such as physical verification](https://aws.amazon.com/ec2/instance-types/memory-optimized/). It appears in the us-west-2 price list but not in the us-east-1 list we checked. That is one reason for choosing us-west-2.
- [X8i scales to 6 TB](https://aws.amazon.com/ec2/instance-types/x8i/) [V] for outlier jobs.
- X9gdz, the high-frequency Graviton5 option, is [in preview in us-west-2](https://aws.amazon.com/about-aws/whats-new/2026/12/high-frequency-graviton5-ec2-x9gdz/). Do not plan production on it yet.

### 5.1 Compute scaling order by stage

Moving from front end to signoff, the number of instances generally falls and the size of each one grows. This table ranks the batch stages by monthly instance-hours in the platform case (section 11.2).

| Order | Stage | Instance-hours a month [A] | Memory per job [A] | How it scales |
|---:|---|---:|---|---|
| 1 | Simulation | 4,454 | 4 GB | Out: thousands of small jobs, about 14 per server |
| 2 | Formal | 1,200 | 128-512 GB | Out by property; up when a proof runs out of memory |
| 3 | Place and route, extraction | 900 | 256-768 GB | Up: one large server per block |
| 4 | Gate-level simulation, ATPG, equivalence | 800 | 32-256 GB | Out by test or block |
| 5 | Lint, CDC, compile, coverage merge | 600 | 8-32 GB for lint and CDC | Out: short jobs, several per server |
| 6 (tie) | Synthesis, DFT insertion | 500 | 64-256 GB | Faster cores first, then one job per block |
| 6 (tie) | STA | 500 | 256-512 GB | Out by scenario, one server each |
| 8 | DRC, LVS | 300 | 4-16 GB per vCPU | Out: one job spread over 48-256 vCPUs |
| 9 | Power, IR drop | 250 | 512-1,024 GB | Up: the largest memory on a single server |

Desktops, emulation, FPGA prototypes and tape-out are left out because they are not batch scaling workloads.

The order changes at peak. Servers needed at once for the platform case:

| Stage | Servers at peak [E] | What sets the number |
|---|---:|---|
| STA | 12 | 12 timing scenarios, one server each |
| Simulation | 11 | 150 licenses, 14 jobs per server |
| Place and route | 8 | 8 parallel runs, one server each |
| DRC, LVS | 1-6 per run | 48-256 vCPUs, with 48 on each x8aedz.12xlarge |

Licenses, not servers, limit simulation. The `regress` partition in Appendix C allows 120 nodes [A], about 10 times what 150 licenses can use [E]. Treat the extra nodes as headroom. With more licenses, simulation moves far ahead of every other stage.

### 5.2 Summary: AWS services used for EDA

The chip-design flow uses 35 core AWS services and purchase options. AI assistance adds 6, and 3 more are alternatives. A greenfield build adds 3. This summary is organized by design stage. Appendix E is the full reference: it adds the factory services and gives a section for every service.

| Service | What it does for EDA | Stages or use |
|---|---|---|
| **Compute and scheduling** | | |
| Amazon EC2 | Runs every EDA job, desktop and license server: M8a, M8azn, R8a, X8aedz, X8i | All |
| EC2 Spot | Cuts the cost of short, restartable jobs | Lint, CDC, simulation, formal bug hunting |
| EC2 On-Demand Capacity Reservations | Holds scarce large-memory instances | Place and route, signoff, at peak |
| EC2 F2 | FPGA prototype | Prototype, driver work |
| EC2 G6 | GPU desktops | Layout viewing |
| AWS Parallel Computing Service (PCS) | Managed Slurm: queues, priorities, license-aware limits, job records | All batch stages |
| **Storage and data movement** | | |
| Amazon FSx for NetApp ONTAP | Golden data, tools, PDKs, IP and read-only builds | All |
| Amazon FSx for Lustre | Fast work area | Simulation through DRC and LVS |
| Amazon S3 | Archive, FPGA images, metrics data and locked releases | Prototype, results, tape-out |
| Amazon EBS | Instance disks and local temp space | Formal, other jobs without NVMe |
| Amazon EFS | Small home directories and automation state | Shared; not for regressions |
| AWS DataSync | First bulk copy and scheduled syncs from on-premises | Setup, hybrid work |
| **Network and desktops** | | |
| Amazon VPC | Private subnets and endpoints | All |
| AWS Direct Connect | Main link to on-premises storage and users | All hybrid work |
| AWS Site-to-Site VPN | Pilot link, then backup | All hybrid work |
| AWS Transit Gateway | Connects accounts and on-premises networks | All |
| Amazon DCV | Remote desktops that keep design data in AWS | RTL entry, debug, layout |
| **Security and governance** | | |
| AWS IAM | Permissions for people, jobs and services | All |
| AWS IAM Identity Center | Single sign-on with MFA | All |
| AWS Organizations | Separate design, tape-out, AI and log accounts | All |
| AWS KMS | Encryption keys by project and data class | All |
| AWS Secrets Manager | Stores service credentials | All |
| AWS CloudTrail | Audit record of account activity | All, most important at tape-out |
| Amazon GuardDuty | Detects suspicious activity | All |
| AWS Security Hub | Collects security findings | All |
| Amazon Macie | Finds sensitive data in exchange buckets | IP exchange |
| **Monitoring, cost and operations** | | |
| Amazon CloudWatch | Metrics, alarms and logs | All |
| AWS Data Exports | Billing data with cost per Slurm job | All batch stages |
| Amazon Managed Grafana | Cost and quality dashboards | All |
| Amazon Athena | SQL queries on job, coverage and billing data in S3 | All |
| AWS Glue Data Catalog | Table definitions for Athena | All |
| AWS Budgets | Alerts against the monthly limits | All |
| Compute Savings Plans | Lower rates for stable compute use | All, after 60-90 days |
| AWS Enterprise Support | Technical support | All |
| AWS CloudFormation | Deploys resources Terraform does not cover | Setup |
| **AI assistance, optional** | | |
| Amazon Bedrock | Models for questions, log explanations and code drafts | Spec, RTL, testbench, debug |
| Bedrock Knowledge Bases | Cited answers from specs, documents and bug tickets | Spec, RTL, debug |
| Bedrock Guardrails | Filters sensitive content and checks answers against sources | All AI use |
| Bedrock AgentCore | Runs the log-triage agent with limited tools | Regression triage |
| AWS Lambda | Checks agent requests before they reach Slurm | Agent job launches |
| Amazon SageMaker AI | Job-memory prediction, test ranking, custom RTL models | Scheduling, simulation, RTL |
| **Greenfield build, section 8** | | |
| AWS Control Tower | Sets up the accounts, guardrails and central logs | Setup |
| AWS Directory Service | Managed Active Directory for Linux users and groups | All |
| AWS Client VPN | Private access for engineers when there is no data center link | All remote work |
| **Alternatives, only if needed** | | |
| AWS ParallelCluster | Slurm with full configuration control | Replaces PCS |
| Amazon FSx for OpenZFS | Low-latency builds or many small clones | Replaces ONTAP where FlexCache is not needed |
| Amazon S3 Vectors | Search index with customer-controlled keys and network | Changes the AI search store |

For a first pilot, the services that matter most are EC2, PCS, ONTAP, Lustre, S3 and DCV. They run the jobs, hold the data and give engineers access. The network, security and cost services must be in place before customer design data moves in.

## 6. Deployment options: burst, hybrid and full cloud

This choice comes first because it decides which parts of the section 7 architecture you need.

### 6.1 Options compared

| Criterion | A. Burst | B. Cloud-primary hybrid | C. Full cloud |
|---|---|---|---|
| Where golden data lives | On-premises | One place per project; new projects in AWS | AWS |
| What runs in AWS | Simulation, lint, some formal | All stages for migrated projects; peaks for the rest | Everything except physical emulators |
| Data movement | Snapshot of build and libraries out, results back | FlexCache for reads; project cutover at a milestone | One-time migration |
| WAN dependency | High during runs | Medium | Low for compute, high for user access |
| License design | On-premises server at first; latency risk | Pools split or moved to AWS | All servers in AWS |
| Main strength | Fast start, low change | Balanced risk; keeps existing hardware useful | Simplest long-term operation |
| Main weakness | Two environments; result copy-back | Needs clear data ownership | Largest change and contract effort |
| Fits | Regression peaks, data center has 2+ years left [A] | Hardware refresh in 12-24 months [A] | New company, data center exit, distributed team |

### 6.2 Data-movement rules

These rules apply to all three options.

1. One writable copy. Each dataset has a single owner site; every other site has a read cache or a dated snapshot.
2. Move builds, not workspaces. Compile once, publish an immutable build ID, and run every test from it.
3. Triage in place. Return summaries, coverage and failing-test files only.
4. Never open the same place-and-route database from two sites.
5. Keep PDK copies to a minimum, with a register of every copy.

### 6.3 Recommendation

| Starting point | Choose | Then follow |
|---|---|---|
| Existing data center | Option B, with option A as wave 1 | Section 9 |
| No data center | Option C from the start | Section 8 |

Starting option B with option A proves licensing, storage and security on work that can be rerun. Reconsider option C when the on-premises hardware reaches end of support, or when fewer than 20% of jobs still run there [A].

## 7. Reference architecture on AWS

This section shows the recommended hybrid, option B. A greenfield build uses the same AWS side without the on-premises parts; section 8.1 lists the differences.

### 7.1 Topology

```mermaid
flowchart TB
  subgraph ONP["On-premises"]
    USERS["Engineers"]
    LSF["LSF cluster"]
    NAS["NetApp origin"]
  end
  USERS --> NET
  LSF -.->|"burst option"| NET
  NAS <-->|"FlexCache"| NET
  NET["Direct Connect<br/>with VPN backup<br/>Transit Gateway"]
  subgraph SHARED["Shared services account"]
    IDP["IAM Identity Center<br/>and directory"]
    LIC["License servers<br/>on EC2"]
  end
  subgraph DESIGN["Design account"]
    DCV["Amazon DCV<br/>desktops"]
    PCS["PCS Slurm<br/>controller"]
    NODES["EC2 compute<br/>node groups"]
    ONTAP["FSx for ONTAP"]
    LUSTRE["FSx for Lustre"]
    VPCE["VPC endpoints"]
  end
  TO["Tape-out account<br/>restricted workspace<br/>small cluster<br/>S3 with Object Lock"]
  AI["AI account<br/>Bedrock and AgentCore"]
  S3["S3 archive and<br/>data exchange"]
  CT["Security and log accounts<br/>CloudTrail and logs in S3"]
  NET --> DCV
  NET -.-> NODES
  NET <--> ONTAP
  IDP -->|"sign-in"| DCV
  DCV --> PCS
  PCS --> NODES
  LIC -->|"licenses"| NODES
  NODES --> ONTAP
  NODES --> LUSTRE
  NODES --> VPCE
  LUSTRE <--> S3
  VPCE --> S3
  VPCE --> AI
  ONTAP -->|"approved release"| TO
  DESIGN -->|"audit logs"| CT
  TO -->|"audit logs"| CT
  classDef work fill:#dbeafe,stroke:#2563eb,color:#111827
  classDef store fill:#dcfce7,stroke:#15803d,color:#111827
  classDef gate fill:#fef3c7,stroke:#b45309,color:#111827
  classDef ai fill:#ede9fe,stroke:#7c3aed,color:#111827
  classDef ext fill:#f3f4f6,stroke:#4b5563,color:#111827
  class DCV,PCS,NODES,LIC work
  class ONTAP,LUSTRE,S3 store
  class AI ai
  class TO gate
  class USERS,LSF,NAS,NET,IDP,VPCE,CT ext
  style ONP fill:#fafafa,stroke:#9ca3af,color:#111827
  style SHARED fill:#fafafa,stroke:#9ca3af,color:#111827
  style DESIGN fill:#fafafa,stroke:#9ca3af,color:#111827
```

All AWS accounts shown are in us-west-2 [A]. The design account uses private subnets in one primary Availability Zone. Transit Gateway sits in the shared services account.

### 7.2 Data flow

```mermaid
flowchart TD
  GIT["Source control<br/>RTL and testbench"] --> BUILD["Build and elaborate"]
  BUILD --> SNAP["Immutable build on ONTAP"]
  SNAP --> SIM["Simulation runs"]
  SNAP --> IMPL["Synthesis, place and route"]
  PDK["PDK and IP, read-only"] --> IMPL
  SIM --> SCR["Lustre or local scratch"]
  SCR --> KEEP{"Keep?"}
  KEEP -->|"no"| DEL["Delete after 7 days"]
  KEEP -->|"yes"| DB["Results store<br/>summaries, coverage<br/>failing logs, seeds, waves"]
  DB --> LAKE["S3 metrics data lake"]
  LAKE --> DASH["Cost and quality<br/>dashboards<br/>Managed Grafana"]
  IMPL --> LUS["Lustre work area"]
  LUS --> SIGN["STA, IR drop, DRC, LVS"]
  SIGN -->|"logs"| DB
  SIGN -->|"signed-off data"| GOLD["Golden results on ONTAP"]
  GOLD --> REL["Tape-out package"]
  REL --> ARC["S3 Object Lock archive"]
  classDef work fill:#dbeafe,stroke:#2563eb,color:#111827
  classDef store fill:#dcfce7,stroke:#15803d,color:#111827
  classDef gate fill:#fef3c7,stroke:#b45309,color:#111827
  class BUILD,SIM,IMPL,SIGN,DASH,DEL work
  class GIT,SNAP,PDK,SCR,DB,LAKE,LUS,GOLD,REL,ARC store
  class KEEP gate
```

DRC and other flow logs also go to the results store. The 7-day retention is an assumption [A].

**Dashboards.** Use Amazon Managed Grafana for the cost and quality dashboards. It reads both [Amazon Athena](https://docs.aws.amazon.com/grafana/latest/userguide/Athena-adding-AWS-config.html), for job, coverage and billing data in S3, and [Amazon CloudWatch](https://docs.aws.amazon.com/grafana/latest/userguide/adding-CloudWatch-AWS-config.html), for live platform metrics. Table definitions sit in the AWS Glue Data Catalog. Billing data arrives through AWS Data Exports. Users sign in through IAM Identity Center. With 5 editors and 40 viewers [A], at [$9 and $5 a month each](https://aws.amazon.com/grafana/pricing/) [V], it costs about $245 a month [E]. The "Other AWS" allowance in section 11.3 covers this.

### 7.3 Scheduling

Recommendation: PCS with Slurm for new clusters, on Slurm 25.11 or later. Check the [PCS version calendar](https://docs.aws.amazon.com/pcs/latest/userguide/slurm-versions.html) before choosing.

| Option | Use when | Limits to plan for |
|---|---|---|
| AWS PCS | You want a managed Slurm controller and accounting database | Defaults of [10 queues and 10 node groups per cluster, 5 clusters per Region](https://docs.aws.amazon.com/pcs/latest/userguide/service-endpoints-quotas.html) [V], adjustable. Only [listed Slurm settings](https://docs.aws.amazon.com/pcs/latest/userguide/slurm-custom-settings-cluster.html) can be changed. |
| AWS ParallelCluster | You need full slurm.conf control, on-premises nodes in the cluster, or a custom build | You operate and upgrade the head node. AWS publishes an [EDA-focused sample built on it](https://github.com/aws-samples/aws-eda-slurm-cluster) with license-aware scheduling. |
| IBM LSF with Resource Connector | Existing LSF scripts, License Scheduler policies and support contract | Commercial license. The [`awsv2` connector needs Fix Pack 16](https://www.ibm.com/docs/en/spectrum-lsf/10.1.0?topic=wn-whats-new-in-lsf-101-fix-pack-16) with recent Python and Boto3. [EC2 Fleet mixes On-Demand, Reserved and Spot](https://www.ibm.com/docs/en/spectrum-lsf/10.1.0?topic=connector-using-amazon-ec2-fleet). |

A PCS case study in chip design exists: Amazon reports that its [Leo team went from 300,000 to 1.3 million jobs a month, cut cost by over 30%, and reduced queue waits from 4-6 hours to near zero](https://aws.amazon.com/solutions/case-studies/amazon-leo-pcs/) [V]. It is an Amazon-internal customer, so treat the result as directional.

#### Slurm on PCS versus LSF

| Criterion | Slurm on PCS | IBM LSF | Edge |
|---|---|---|---|
| Operations | AWS runs controller and accounting | Customer runs masters | PCS |
| License awareness | Counts tokens; [no native link to third-party license managers](https://slurm.schedmd.com/faq.html) | [License Scheduler reads FlexNet usage](https://publibfp.dhe.ibm.com/epubs/pdf/c2753081.pdf) and supports ownership and preemption | LSF |
| Cloud scaling | Built in | Resource Connector | PCS for AWS-only |
| Hybrid | Separate clusters, or ParallelCluster for mixed nodes | One cluster can borrow cloud hosts | LSF |
| Script migration | Convert `bsub`, `bjobs`, resource strings and flow-manager hooks | None | LSF for existing users |
| Cost | [PCS controller, node and accounting fees](https://aws.amazon.com/pcs/pricing/) | Commercial license; quote needed | Depends |
| Skills and governance | Open source; [NVIDIA acquired SchedMD in December 2025 and says Slurm stays open source and vendor-neutral](https://blogs.nvidia.com/blog/nvidia-acquires-schedmd/) | IBM roadmap | Neutral |

Decision rule: a new environment uses PCS. An LSF site keeps LSF through wave 1 and moves only after license-sharing behavior is matched in the pilot.

### 7.4 Storage

An AWS and NetApp EDA benchmark describes the split clearly: [functional phases are metadata-heavy with small reads and writes, while physical phases are sequential at 32K and 64K](https://aws.amazon.com/blogs/industries/accelerating-eda-with-the-agility-of-aws-and-netapp-data-services/) [V].

| Service | Role here | Key settings | Do not use for |
|---|---|---|---|
| FSx for NetApp ONTAP | Tools, PDK, IP, project data, golden results, FlexCache | Second generation, Multi-AZ for golden data; separate volumes and export policies per project and PDK; snapshots; capacity-pool tiering for cold data | Unlimited scratch |
| FSx for Lustre | Scratch for regressions and physical design | Persistent SSD at 250 MB/s per TiB; user-provisioned metadata IOPS; lz4 compression; S3 export for selected results | The only copy of anything |
| FSx for OpenZFS | Alternative for low-latency NFS builds or many small clones when FlexCache is not needed | Single-AZ 2 with [up to 400,000 IOPS from disk](https://docs.aws.amazon.com/fsx/latest/OpenZFSGuide/performance.html) [V] | A second platform with no clear owner |
| Amazon EFS | Small shared home directories and automation state | Elastic throughput | Regression run directories |
| Local NVMe or EBS | Tool temp space, simulation run directories | Set `TMPDIR` to local disk; delete at job end | Data that other nodes need |
| S3 | Archive, data exchange, metrics lake | Versioning, KMS, lifecycle rules, Object Lock for releases | Direct tool work areas |

### 7.5 Remote desktops

Use [Amazon DCV, the current name for NICE DCV](https://aws.amazon.com/blogs/aws/nice-desktop-cloud-visualization-dcv-is-now-amazon-dcv/). It has [no extra charge on EC2](https://docs.aws.amazon.com/dcv/latest/adminguide/what-is-dcv.html).

| Need | Choice |
|---|---|
| RTL and verification | M8i or M8a Linux desktops, no GPU |
| Layout viewing | G6 with GPU, for a few users |
| Scheduler access | Desktops are ordinary EC2 instances outside PCS. Each one connects to the cluster as a [standalone login node](https://docs.aws.amazon.com/pcs/latest/userguide/working-with_login-nodes_standalone.html), so engineers submit jobs from the desktop. Only root should be able to read the cluster secret. |
| Heavy sessions | Large waveform or GUI debug sessions run as jobs in the `interactive` partition, not on the desktop |
| Portal | Start with a small brokered DCV pool. Evaluate [Open OnDemand, EF Portal, or Engineering Development Hub](https://aws.amazon.com/blogs/hpc/whats-next-for-research-and-engineering-studio-on-aws/) if self-service is needed. |
| Controls | Clipboard, file transfer and USB redirection disabled for PDK and layout roles; idle stop at 2 hours [A] |

RES is excluded for the reason in D6. Existing RES users should plan an exit before 30 September 2027.

Base OS: RHEL or Rocky Linux 8.10 or 9.x, subject to each tool release. Synopsys lists [RHEL and Rocky 8.4+ and 9.x](https://www.synopsys.com/support/licensing-installation-computeplatforms/compute-platforms/compute-platforms-roadmap.html), and the ESD Alliance marks [RHEL 8 as deprecated and RHEL 9 as active](https://www.semi.org/en/communities/esda/OSRoadmap).

## 8. Greenfield build on AWS

Use this section when there is no existing data center, scheduler or design storage: a new company, a new design center, or a team that must stand apart from its parent. If you already run EDA on-premises, use section 9 instead. This section replaces the migration phases in section 9 and their metrics in section 9.1. The success scorecard (section 9.2) and review rhythm (section 9.3) apply to both paths.

A greenfield team starts with option C from section 6, full cloud. There is precedent: a 2019 sponsored case study says [Astera Labs had no data center and designed and verified a large chip from start to finish on AWS](https://www.hpcwire.com/2019/11/11/six-nines-it-astera-labs-case-study-revolutionizing-semiconductor-eda-workflows-with-aws/) [V]. Synopsys also describes the company as [100% cloud-based in development](https://www.synopsys.com/content/dam/synopsys/cloud/success-story/astera-labs-cloud-success-story.pdf) [V].

### 8.1 What changes without a data center

| Topic | Greenfield choice | Why |
|---|---|---|
| Scheduler | AWS PCS with Slurm only | No LSF scripts or policies to preserve |
| Network | AWS Client VPN for users; Site-to-Site VPN only if there is an office | No on-premises storage to link, so no Direct Connect, FlexCache or DataSync at the start |
| Directory | AWS Managed Microsoft AD for Linux users and groups, connected to IAM Identity Center | [PCS nodes can use Microsoft Active Directory for multi-user access](https://aws.amazon.com/pcs/faqs/). Set user and group IDs once, because changing them later means rewriting file ownership. |
| Licenses | All servers on EC2 in the design Region | Shortest path to the jobs, and no servers to move later |
| Proof of correctness | Foundry reference flow, vendor test cases and the MAC array | There is no older environment to compare results with |
| Success baseline | The first 3 months of measured use [A] | No previous projects to compare with. Do not claim an improvement before then. |
| FPGA and emulation | EC2 F2 first; rent hosted emulation if needed | Avoids building a lab before it is needed |

### 8.2 Decisions to get right first

These are hard or slow to change after design work starts.

| Decision | Recommendation | What happens if it is wrong |
|---|---|---|
| Region | us-west-2 [A], after foundry, export and customer checks | Licenses, PDK approval and data all have to move |
| Accounts | Set up with AWS Control Tower. Keep separate accounts for shared services, design, AI and tape-out, plus [Log Archive and Audit accounts](https://docs.aws.amazon.com/prescriptive-guidance/latest/designing-control-tower-landing-zone/setup.html). | Splitting data and access later stops work |
| PCS cluster size | Medium from day one. [Cluster size cannot be changed after creation, and Small tracks only 256 jobs against 8,192 for Medium](https://docs.aws.amazon.com/pcs/latest/userguide/working-with_clusters_size.html) [V]. | A weekend regression of 20,000 simulations [A], packed four to a job, is 5,000 jobs [E] and would not fit, and the cluster must be rebuilt |
| License binding | Ask each vendor which host ID it supports on EC2 before ordering keys. An AWS engineer's guide says [network-interface MAC binding is common but is not what vendors officially recommend for cloud](https://builder.aws.com/content/3Doi7coovAgolsB3F56I7BiOOpl). | License keys must be reissued |
| Storage layout | Separate ONTAP volumes for tools, PDK, IP, projects and golden results, with one fixed path for each | Scripts and access rules must be rewritten |
| Naming and tags | Project, block, stage and cost center on every resource and job | Cost per project cannot be recovered later |

### 8.3 Build order

```mermaid
flowchart TD
  A["Weeks 1-4<br/>Vendor, foundry and<br/>export approvals"]
  B["Weeks 1-3<br/>Accounts, guardrails, logs<br/>quota requests"]
  C["Weeks 3-5<br/>VPC, Client VPN<br/>directory, KMS keys"]
  D["Weeks 4-6<br/>ONTAP, Lustre, S3<br/>source control"]
  E["Weeks 5-8<br/>License servers<br/>tool installs"]
  F["Weeks 6-9<br/>PCS cluster, images<br/>DCV desktops"]
  G{"Platform<br/>ready?"}
  H["Weeks 10-15<br/>MAC array through<br/>all 11 stages"]
  P["PDK and IP loaded<br/>once storage is ready"]
  I{"Accepted?"}
  J["Week 16<br/>Physical design opens"]
  K["Week 10<br/>RTL and verification open"]
  B --> C
  C --> D
  D --> E
  D --> F
  A -->|"licenses cleared"| E
  A -->|"PDK cleared"| P
  E --> G
  F --> G
  G -->|"yes"| K
  G -->|"yes"| H
  P --> H
  H --> I
  I -->|"yes"| J
  I -->|"fix and rerun"| H
  classDef work fill:#dbeafe,stroke:#2563eb,color:#111827
  classDef store fill:#dcfce7,stroke:#15803d,color:#111827
  classDef gate fill:#fef3c7,stroke:#b45309,color:#111827
  classDef ext fill:#f3f4f6,stroke:#4b5563,color:#111827
  class B,C,E,F,H,J,K work
  class D,P store
  class G,I gate
  class A ext
```

All weeks are assumptions [A]. Vendor and foundry approvals are the most likely cause of delay. RTL and simulation that use no PDK data can start at week 10 while PDK approval continues.

The six-week MAC array run assumes that its RTL, constraints and testbench are finished before week 10 [A]. It proves the platform; it does not design the block. If they are not ready, use another small finished block, or allow the 16-24 weeks in section 3.2.

Front-loading starts here too. Once physical design opens in week 16, run trial place and route on each early netlist instead of waiting for RTL freeze.

| Step | Action | AWS services | Owner | Done when |
|---:|---|---|---|---|
| 1 | Get written approval for tools, PDK and users in this AWS environment | None | Procurement, foundry liaison, export counsel | Each approval is filed, with its limits |
| 2 | Create the accounts. Limit Regions and services. Send all logs to a locked archive. | Control Tower, Organizations, IAM Identity Center, CloudTrail, GuardDuty, Security Hub | Platform lead | A test account cannot use a blocked Region |
| 3 | Request quotas and set budgets (section 8.4) | Service Quotas, AWS Budgets, Data Exports | Platform lead | Increases are visible in the console |
| 4 | Build the private network with no public design systems. Give users VPN access with MFA. | VPC, Transit Gateway, VPC endpoints, Client VPN | Platform lead | Users reach private addresses only |
| 5 | Set up the directory, Linux user and group IDs, and encryption keys | Directory Service, KMS, Secrets Manager | CAD/IT | One login works on desktop, node and storage |
| 6 | Create storage and test a restore. Install a Git or Perforce server on EC2. | FSx for ONTAP, FSx for Lustre, S3, EC2, EBS | CAD/IT | A deleted file is restored within the 4-hour RTO |
| 7 | Bring tools in through one download host, scan them, then publish read-only versions | EC2, S3, FSx for ONTAP | CAD | Every tool starts and checks out a license |
| 8 | Install license servers and practice a failover | EC2, CloudWatch | CAD with vendors | A standby server serves licenses |
| 9 | Build the machine image and the queues in Appendix C. Start with `interactive`, `frontend`, `regress` and `impl`. Add `formal`, `pnr`, `signoff` and `pv` before step 11. | PCS, EC2, EC2 Spot | Platform lead | Nodes start on demand and stop when idle |
| 10 | Open desktops, with clipboard and file transfer off for PDK users | Amazon DCV on EC2 | CAD/IT | An engineer can debug a waveform comfortably |
| 11 | Run the MAC array through all 11 stages (section 8.5) | All of the above | Stage owners | Every acceptance check passes |
| 12 | Open physical design. Add the tape-out account before the first release. | Capacity Reservations, S3 Object Lock | Physical design lead | A practice release passes two-person approval |

Build everything from the Terraform modules in Appendix D. Leave out `hybrid/` and `smart-fab/` at first. Add the AI modules after step 11, starting with the internal-document assistant in section 10.2.

### 8.4 Quotas to request in week 1

New accounts start almost empty. AWS documents default limits of [5 vCPUs for standard On-Demand instances and 0 for X, G and F instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-on-demand-instances.html), with [the same values for Spot](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-limits.html) [V]. Your console shows the values that apply to your account.

| Quota, in the design account | Default [V] | First request [A] | Before tape-out [A] | Covers |
|---|---:|---:|---:|---|
| Standard On-Demand vCPUs (M, R) | 5 | 512 | 1,280 | Desktops, synthesis, formal, STA. At full peak, STA needs 768, and desktops and license servers 186, or 954 together [E]. The rest covers formal, synthesis and equivalence runs. |
| Standard Spot vCPUs | 5 | 256 | 512 | Simulation. At 150 licenses, about 11 m8a.4xlarge servers or 176 vCPUs are enough [E]. |
| X On-Demand vCPUs | 0 | 96 | 768 | Place and route, DRC, IR drop. Full peak needs 544 [E]: 192 for eight x8aedz.6xlarge, 288 for six x8aedz.12xlarge and 64 for one x8i.16xlarge. The rest is headroom for a second DRC or IR drop run. |
| G On-Demand vCPUs | 0 | 32 | 80 | Layout desktops, 16 vCPUs each |
| F On-Demand vCPUs | 0 | 0 | 24 | One f2.6xlarge FPGA prototype |
| PCS compute node groups per cluster | 10 | 30 | 30 | Appendix C needs about 21 [E] |

A quota is permission, not capacity. Reserve scarce X instances for tape-out weeks. Capacity Reservations [count toward the quota even when unused](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-on-demand-instances.html) and are billed while they are held.

### 8.5 Acceptance checks

Without an old environment to compare with, the platform must prove itself another way.

| Check | How | Pass level [A] |
|---|---|---|
| Tools are installed correctly | Vendor installation tests on the approved OS and CPU | 100% pass |
| Physical flow is correct | Foundry reference design or test cases for DRC, LVS and extraction | Matches the foundry's expected results |
| Results repeat | Run the same MAC array job twice, on different nodes | Same pass/fail; timing and area inside the agreed tolerance |
| Licenses hold up | Stop the primary server during a regression | Service returns within 15 minutes; failed jobs requeue |
| Data can be recovered | Restore a project volume from backup | Within RPO 1 hour and RTO 4 hours |
| Access is contained | Try to export PDK data as an ordinary user | Blocked and logged |
| Cost is visible | Compare one week's bill with job records | At least 95% of compute cost has a project tag |

### 8.6 Cost ramp

| Monthly cost [E] | Foundation, weeks 1-9 | MAC array, weeks 10-15 | Front-end ramp | Steady | Tape-out month |
|---|---:|---:|---:|---:|---:|
| Engineers with desktops [A] | 5 | 15 | 30 | 45 | 45 |
| Batch compute, share of the section 11.2 volume [A] | 1% | 10% | 50% | 100% | 100% plus doubled signoff |
| Batch compute | $242 | $2,417 | $12,084 | $24,168 | $38,986 |
| Desktops and license servers | $443 | $1,396 | $2,296 | $3,460 | $3,460 |
| PCS, Medium | $3,142 | $3,211 | $3,518 | $3,902 | $3,902 |
| FSx for ONTAP | $1,920 | $3,680 | $7,361 | $8,258 | $8,258 |
| FSx for Lustre | $1,272 | $3,180 | $6,360 | $6,360 | $6,360 |
| S3 | $100 | $200 | $799 | $1,997 | $1,997 |
| Client VPN | $196 | $296 | $446 | $596 | $596 |
| AI services | $0 | $0 | $1,000 | $3,000 | $3,000 |
| Other AWS, 15% | $1,097 | $2,157 | $5,080 | $7,761 | $9,984 |
| AWS before support | $8,412 | $16,537 | $38,943 | $59,502 | $76,543 |
| Enterprise Support | $5,000 | $5,000 | $5,000 | $5,950 | $7,654 |
| AWS with support | $13,412 | $21,537 | $43,943 | $65,453 | $84,198 |


EDA licenses are extra. Assumptions behind the table:

- It uses the section 11 prices, one Region and one primary Availability Zone [A].
- Storage grows in steps [A]: ONTAP SSD of 3, 5 and 10 TB, and Lustre of 4,800, 12,000 and 24,000 GB.
- Client VPN uses the us-west-2 [list rates of $0.10 per subnet association-hour and $0.05 per connection-hour](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonVPC/current/us-west-2/index.json) [V]. The directory is inside the 15% allowance.
- Steady use is $3,531 a month below the hybrid case [E], mainly because there are no Direct Connect ports.
- The steady and tape-out months stay inside the $75,000 and $125,000 limits [A].

Choices that keep the early months small:

- Start storage small. On second-generation ONTAP, [SSD capacity can be raised, usually within minutes, and lowered later](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/storage-capacity-and-IOPS.html) [V].
- Keep no idle compute nodes. Stop desktops after 2 idle hours [A].
- Wait for 60-90 days of real use before buying Savings Plans [A].
- Add Direct Connect only when a real need appears, such as a permanent office with large data transfers.

### 8.7 When to add more

| Trigger [A] | Add |
|---|---|
| A permanent office with steady, heavy traffic | Direct Connect, with VPN as backup |
| An acquired team with its own data center | The migration plan in section 9, for that team only |
| License waits above 15% of job time for 4 weeks | More licenses before more servers |
| More than 400 nodes or 6,000 jobs at once | A second PCS cluster, split by project. Medium allows [512 nodes and 8,192 jobs](https://docs.aws.amazon.com/pcs/latest/userguide/working-with_clusters_size.html) [V]. |
| First tape-out scheduled | Tape-out account, capacity reservations and the $125,000 monthly ceiling |

Recommendation: build the smallest complete platform, prove it with the MAC array, then grow it when measurements show a need. For a greenfield team, this plan replaces the section 9 migration phases and the first two roadmap windows in section 15.4. Sections 9.2 and 9.3 still apply.

## 9. Migration plan for an existing on-premises team

Use this plan when EDA already runs in your own data center. With no data center, use section 8, then return to sections 9.2 and 9.3.

Durations are assumptions [A] and depend mainly on vendor and foundry approvals.

| Phase | Work | Exit gate | Rollback |
|---|---|---|---|
| Assess, weeks 1-4 | 90 days of LSF logs, license logs, NFS counters, tool and OS inventory, data classes, contracts | Baseline signed; approvals requested | None needed |
| Foundation, weeks 3-8 | Accounts, network, KMS, logging, ONTAP, license servers, PCS | Security review passed; restore test passed | Remove environment |
| Pilot, weeks 6-12 | Finished MAC array RTL through all stages, then one real block's nightly regression | Same tool versions produce matching pass/fail and QoR within agreed tolerance; vendor and foundry approval in writing | Keep on-premises as master |
| Wave 1, months 4-5 | Regression, lint, formal. Trial place and route on snapshots of early netlists. | 4 weeks meeting targets; first trial results reviewed | Redirect queue to on-premises LSF |
| Wave 2, months 6-8 | Synthesis, DFT, equivalence, STA | One block closed in AWS | Return snapshot at block milestone |
| Wave 3, months 9-12 | Place and route, IR drop, DRC/LVS for a new project | Shadow signoff matches | Return only at a milestone, never mid-ECO |
| Cutover | New projects start in AWS; old ones finish where they began | One successful tape-out | On-premises retained 90 days after tape-out |

**Why place and route appears twice.** Production place and route moves last because its database is live, long-running and tied to signoff, so a failed move is expensive. That would delay the benefit in D11, so trial runs start in wave 1:

- Each trial uses a one-way snapshot of the netlist, constraints and floorplan. Nothing is written back to the live database.
- Results are advice on congestion, timing and floorplan. They are never used for signoff.
- Trials need foundry approval for PDK use in AWS, and a place-and-route license that is free.
- Before wave 3, they use the 900 place-and-route hours a month already in the section 11.2 model [A], so the baseline cost does not change. The larger push in section 11.5 costs extra.

Rules: freeze tool, PDK and OS versions during comparison; do not cut over within 8 weeks of a tape-out [A]; rehearse license failover and data restore before each wave.

### 9.1 Progress metrics by migration phase

| Phase | Progress measure | Ready to move on when [A] |
|---|---|---|
| Assess | Workloads with a measured baseline, %; approvals received against requested | 90% of core-hours baselined; every approval has an owner and date |
| Foundation | Security controls passed, %; restore and license failover tests passed | 100% of required controls; restore within the 4-hour RTO |
| Pilot | Stages run in AWS, of 11; pass/fail match with on-premises | 11 of 11; every mismatch explained |
| Wave 1 | Regression, lint and formal core-hours in AWS, %; blocks with a trial place-and-route result | 80% for 4 consecutive weeks; no rollback in that time |
| Wave 2 | Blocks taken through synthesis and STA in AWS | 1 block closed with QoR inside the agreed tolerance |
| Wave 3 | Physical stages passing shadow signoff | 100% match, or each difference accepted by the signoff lead |
| Cutover | New projects started in AWS, % | 100% of new projects; 1 tape-out completed |

### 9.2 Customer success scorecard

This scorecard applies to migration and greenfield teams. A greenfield team uses its first 3 months of measured use as the baseline [A].

For a migration, measure every baseline during assessment, using the same definition before and after. Without a baseline, report the value but do not claim an improvement.

| Outcome | Metric | How to measure | Target [A] |
|---|---|---|---|
| Faster schedule | RTL freeze to tape-out | Milestone dates, against the last two projects | 10% shorter, with unchanged exit criteria |
| | ECO-to-signoff loop | ECO start to clean signoff, median | 20% shorter |
| Faster feedback | Nightly regression finish, for the 6,000-test nightly set | Scheduler end time | Done by 07:00 on 95% of nights |
| | Queue wait, 95th percentile | Scheduler accounting | 50% lower |
| Better license return | License wait | Pending reason and license denials | 25% lower at the same license count |
| | License use while jobs wait | License server logs | At least 85% |
| Predictable cost | Cost per nightly regression | Compute, scheduler node fee, storage and license cost added together | No more than baseline by end of wave 2 |
| | Monthly AWS spend against forecast | Cost data by project tag | Within 10% |
| Reliability | Reruns caused by infrastructure | Requeues and failure codes | Under 1% of jobs |
| | Recovery | Quarterly restore test | RPO 1 hour, RTO 4 hours |
| Silicon quality | Escaped functional bugs; first-silicon result | Post-silicon bug log | No worse than the last two projects |
| IP protection | Unapproved exports; overdue access reviews | Audit log and access reviews | 0 and 0 |
| Adoption | Active users on AWS, % of the wave's target team | Desktop and scheduler logs | 80% within 8 weeks of each wave |
| | Engineer satisfaction | Quarterly 5-point survey | At least 4.0 |
| Self-sufficiency | Incidents closed by the customer's own team | Ticket system | 80% by cutover |

Schedule and silicon results arrive late and depend on more than the platform. Use feedback time, license wait, cost and adoption as the early signals, and do not credit the platform alone for a tape-out result.

### 9.3 Review rhythm

Both paths use these reviews. A greenfield team reviews its build steps (section 8.3) in place of migration waves.

| Review | Audience | Content | Decision |
|---|---|---|---|
| Daily | Verification and CAD/IT leads | Regression finish, failures, queue and license wait | Fix or rerun |
| Weekly | Stage owners | Section 3.3 metrics, gate forecast, waivers | Move people, licenses or capacity |
| Monthly | Engineering and finance leads | Sections 9.1 and 9.2, cost by project | Continue, hold or roll back the wave |
| Quarterly | Executive sponsor | Outcomes against baseline, top risks, survey | Funding and next scope |

Mark a metric green when it meets target, amber when it misses once, and red when it misses two reviews in a row [A]. A red metric needs an owner and a recovery date. Hold the next wave if silicon quality, IP protection or recovery is red, whatever the other results show.

## 10. AI-assist architecture

Principle: a model can draft, search, summarize and propose. Only deterministic tools and authorized people can accept.

### 10.1 AI layer

```mermaid
flowchart TB
  ENG["Engineer<br/>DCV, IDE or chat"] --> APP["Internal assistant<br/>SSO sign-in"]
  ENG --> CT["Coding tool on<br/>remote desktop"]
  APP --> RT["AgentCore Runtime<br/>in VPC"]
  RT --> KB["Knowledge Bases<br/>by data class"]
  KB --> DOCS["Specs, tickets<br/>approved docs"]
  RT --> GW["AgentCore Gateway<br/>and Policy"]
  GW --> RO["Read-only tools<br/>job status, logs<br/>coverage"]
  GW --> LT["Launch tool<br/>approved templates"]
  LT --> HA{"Within<br/>limits?"}
  HA -->|"yes"| SL["Lambda, then<br/>Slurm REST on PCS"]
  HA -->|"no"| OK["Human approval"]
  OK --> SL
  RT --> GR["Bedrock Guardrails"]
  CT --> GR
  GR --> FM["Approved<br/>Bedrock model"]
  CT --> DR["RTL or testbench<br/>draft on a branch"]
  DR --> GATE{"Automatic<br/>checks pass?"}
  GATE -->|"no: up to<br/>3 repairs"| CT
  GATE -->|"yes"| REV["Two-person review<br/>and merge"]
  classDef work fill:#dbeafe,stroke:#2563eb,color:#111827
  classDef store fill:#dcfce7,stroke:#15803d,color:#111827
  classDef gate fill:#fef3c7,stroke:#b45309,color:#111827
  classDef ai fill:#ede9fe,stroke:#7c3aed,color:#111827
  classDef ext fill:#f3f4f6,stroke:#4b5563,color:#111827
  class RO,LT,SL,DR work
  class KB,DOCS store
  class APP,CT,RT,GW,GR,FM ai
  class HA,OK,GATE,REV gate
  class ENG ext
```

Assistant, agent and coding-tool activity is logged to CloudWatch and S3 for audit. Section 10.4 covers RTL drafting and the checks each draft must pass.

### 10.2 RAG assistant

The assistant answers questions from approved project documents and cites them. These are the design choices.

| Topic | Decision |
|---|---|
| Sources | Project specs, internal methodology, waiver history and bug tickets. Tool manuals and PDK documents only after the vendor or foundry agrees in writing. |
| Service | [Bedrock Managed Knowledge Base, generally available since June 2026](https://aws.amazon.com/about-aws/whats-new/2026/06/amazon-bedrock-managed-knowledge-base/), for general engineering content. Use a customer-managed vector store where private networking, key control or filtering must be proven. We did not find encryption and VPC details in the launch material. |
| Vector store alternative | [S3 Vectors, which supports hybrid search](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors.html) and [works with Bedrock Knowledge Bases](https://aws.amazon.com/s3/faqs/) |
| Tickets | No native Jira connector was listed at launch, so export tickets to S3 on a schedule. A [Jira template also exists for AgentCore Gateway](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-target-integrations.html), though it needs self-hosting setup. |
| Access | One knowledge base per confidentiality domain. Do not depend on metadata filters alone to separate customers or PDKs. |
| Chunking | By spec section, register table, and log signature. Keep document version, block and tool release as metadata. |
| Answers | Must cite document, version and section, or say no source was found |

For the MAC array, useful questions are: "What does the spec say about saturation at the negative limit?" and "Which bugs touched the skew buffer?"

### 10.3 Log-triage and verification agent

The agent turns a night of failures into a short list of likely causes and proposed reruns. Use Bedrock AgentCore. Bedrock Agents Classic is [closed to new customers](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html).

| Step | Mechanism | Type |
|---|---|---|
| 1. Collect failures at regression end | Job event starts a workflow | Deterministic |
| 2. Normalize and group by error signature | Parser and hash | Deterministic |
| 3. Explain each group and link similar bugs | Model with retrieval | AI |
| 4. Propose reruns: same seed with waves, or a narrower test | Model fills an approved template | AI |
| 5. Check limits, submit | Policy, then Slurm | Deterministic |
| 6. Draft ticket with evidence | Model draft, engineer files it | AI and human |

### 10.4 LLM-assisted RTL and testbench drafting

**Decision:** use a Bedrock model through a coding tool as the default way to draft RTL. Trial one EDA vendor's RTL agent beside it. An engineer owns every block, and no draft merges until it passes lint, simulation and formal checks, equivalence checking where a trusted reference exists, and a two-person review.

#### Which tool does what

| Role | Default | Notes |
|---|---|---|
| Drafting tool | A coding tool on the engineer's remote desktop, for example [Claude Code, which calls Bedrock in your own AWS account](https://docs.aws.amazon.com/bedrock/latest/userguide/coding-tools-claude-code.html) | AWS has no RTL-specific product that we found. [Bedrock Guardrails can be applied to it](https://code.claude.com/docs/en/amazon-bedrock). |
| Model | A Bedrock model that supports retention mode `none` | [Models that require retention or human review are blocked in this mode](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html). Check the chosen model first, set the mode on each Bedrock endpoint used, and pin the model version. |
| Context | The block's written spec, coding rules and approved example RTL | No PDK data, foundry documents or third-party IP |
| Checking | The licensed lint, simulation, formal and equivalence tools | Run by CI on Slurm, not by the model |
| Vendor trial | One RTL agent, chosen by the simulator already licensed | See the table below |
| Decision to merge | Block owner and independent reviewer | Never automated |

Pick one vendor agent to trial:

| If you already use | Trial | Status to confirm |
|---|---|---|
| Synopsys VCS and SpyGlass | [Synopsys.ai Copilot Code Advisor, which drafts RTL from plain language with linting](https://www.synopsys.com/blogs/chip-design/synopsys-ai-copilots-chip-design.html) | Vendor states it is commercially available |
| Cadence Xcelium and Jasper | [ChipStack RTL Generation Agent](https://newsroom.cadence.com/press-releases/press-release-details/2026/Cadence-Expands-ChipStack-AI-Super-Agent-with-a-New-Agent-for-RTL-Generation-and-Early-PPA-Optimization/default.aspx) | Early access for select customers, expected in Q4 2026 |
| Siemens Questa | [Questa One RTL Code Agent](https://news.siemens.com/en-us/questa-one-agentic-ai-toolkit/) | [Vendor states it works with any LLM or coding agent](https://www.siemens.com/en-us/products/ic/questa-one/agentic-toolkit/). Confirm use with Bedrock. |

#### What AI may draft

| Level | Work | Rule |
|---|---|---|
| Allowed | Register blocks, datapath, simple control logic, wrappers, testbench scaffolding, assertion drafts, documentation | All checks apply |
| Allowed with a design note first | State machines, buffer control, arbitration, refactoring of working RTL | Engineer approves states, transitions and corner cases before drafting |
| Not allowed | Clock-domain crossings, reset and clock logic, timing constraints, power intent, lint or CDC waivers, ECO netlists | Engineer writes it |

#### How to decide after the trial

Run the same tasks three ways: engineer only, Bedrock, and the vendor agent. Use the MAC array blocks plus the 50 held-out tasks in section 10.6. Different engineers should do each version of a task, so nobody benefits from having solved it before.

| Measure | Keep using AI drafting if [A] |
|---|---|
| Engineer hours per accepted block, including review and rework | At least 20% lower than engineer only |
| Bugs found after merge | No worse than engineer only |
| Blocks passing lint, simulation and formal checks within 3 repairs | At least 60% |
| Cost per accepted block, including tokens, licenses and compute | Lower than the value of hours saved |
| Data or permission violations | 0 |

Choose the vendor agent over Bedrock only if it saves at least 10% more engineer hours after its license cost [A], and its model location, retention and telemetry terms are approved. If neither passes, limit AI to testbenches, assertions and documentation.

### 10.5 Guardrails and IP-leakage controls

| Risk | Control |
|---|---|
| Provider retention | Set Bedrock retention to `none` and enforce it with a service control policy at account and project level. [In this mode, inputs and outputs are not written to durable storage, apart from a narrow legal exception](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html). Models that need retention become unavailable. |
| Training on customer data | AWS states that [Bedrock inputs and outputs are not used to train its models](https://docs.aws.amazon.com/ai/responsible-ai/nova-2-lite/overview.html) |
| Leaving AWS | Block [routing to third-party endpoints, because prompts then leave AWS](https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html). Restrict cross-Region inference by policy. |
| Network path | Private endpoints for Bedrock runtime and AgentCore; no general internet route from agent tools. [Confirm endpoint coverage for each AgentCore plane](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html). |
| Sensitive content | [Guardrails with denied topics, custom patterns and code-aware filters](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html). Block PDK rule numbers, layer names, keys and customer names. |
| Unsupported answers | [Contextual grounding check](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-contextual-grounding-check.html) on responses, plus mandatory citations |
| Cross-project access | Separate roles, knowledge bases, keys and agent memory per project |
| Audit content | Store prompts in a restricted log bucket under the customer's key. Logging can itself copy IP, so set retention and access deliberately. |

Guardrails reduce risk. They are not a DLP boundary; network and identity controls are.

### 10.6 Evaluation framework

| Layer | Test set [A] | Metrics | Release threshold [A] |
|---|---|---|---|
| Retrieval | 200 engineer-written questions with source sections | [Context relevance and coverage](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-evaluation-metrics.html) | Coverage at least 0.85 |
| Answers | Same set, plus 50 unanswerable questions | [Faithfulness](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-evaluation-metrics.html), citation accuracy, correct refusal | Citation accuracy at least 95% |
| Triage | 300 historical failures with known root cause | Top-1 and top-3 cause accuracy, grouping quality, time saved | Top-3 at least 80% |
| Agent actions | 100 scenarios, including prompt injection and over-budget requests | Task success, policy violations, wasted core-hours | 0 executed violations |
| RTL and testbench | 50 internal tasks, held out | Share passing all checks first time, mutation score, review effort, escaped bugs | No worse escaped-bug rate than control group |
| Operations | Live traffic | Cost per accepted result, latency, acceptance rate | Positive net time saved |

Rerun the full set after any change to model, prompt, index or tool release. Use the MAC array as a public-safe regression case, seeded with known bugs: sign extension, saturation limit, skew misalignment and an AXI-Lite handshake error.

### 10.7 Bedrock versus SageMaker AI

| Need | Use | Reason |
|---|---|---|
| Question answering, summaries, agents | Bedrock | No model servers to run |
| Style or format tuning on a supported model | Bedrock [supervised, reinforcement fine-tuning or distillation](https://docs.aws.amazon.com/bedrock/latest/userguide/custom-models.html) | Least operations |
| Open-weight model tuned on proprietary RTL | SageMaker AI [customization](https://docs.aws.amazon.com/sagemaker/latest/dg/customizing-models.html); then private hosting or [import into Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/model-customization-import-model.html) | More control over data, weights and training |
| Runtime, memory or failure prediction for jobs | SageMaker AI tabular model | Structured data; no LLM needed |
| Regression test ranking | SageMaker AI, or vendor tool | Learned from past results |
| Wafer image classification | SageMaker AI | Computer vision (section 12) |

Order of effort: retrieval first, prompts and tools second, fine-tuning last. Fine-tune only when there are at least 1,000 reviewed examples [A] and an evaluation gap that retrieval cannot close. The first SageMaker project should be job-memory prediction, because it improves packing and is easy to verify.

### 10.8 Where vendor AI fits

All benefits listed are vendor-claimed. "Early" means the source did not show general availability for all customers.

| Stage | Synopsys | Cadence | Siemens EDA | Status and use |
|---|---|---|---|---|
| Spec, RTL | [Copilot Code Advisor](https://www.synopsys.com/blogs/chip-design/synopsys-ai-copilots-chip-design.html), [AgentEngineer](https://news.synopsys.com/2026-09-28-Synopsys-Powers-Autonomous-Engineering-with-a-Broad-Portfolio-of-Long-Horizon-Agents-and-Autopilot-Platform) | [ChipStack](https://www.cadence.com/en_US/home/company/newsroom/press-releases/pr/2026/cadence-unleashes-chipstack-ai-super-agent-pioneering-a-new.html) | [Questa One Agentic Toolkit](https://news.siemens.com/en-us/questa-one-agentic-ai-toolkit/), [Fuse EDA AI Agent](https://news.siemens.com/en-us/siemens-fuse-eda-ai-agent/) | Code Advisor is stated as commercially available. AgentEngineer general availability was planned for the end of 2026. ChipStack's [RTL agent was expected in early access in Q4 2026](https://newsroom.cadence.com/press-releases/press-release-details/2026/Cadence-Expands-ChipStack-AI-Super-Agent-with-a-New-Agent-for-RTL-Generation-and-Early-PPA-Optimization/default.aspx). Trial one, as set out in section 10.4. |
| Verification | [VSO.ai: up to 10x fewer coverage holes](https://www.synopsys.com/blogs/chip-design/synopsys-ai-eda-tools.html) [V] | [Verisium](https://newsroom.cadence.com/press-releases/press-release-details/2022/Cadence-Revolutionizes-Verification-Productivity-with-the-Verisium-AI-Driven-Verification-Platform-09-13-2022/default.aspx) failure triage and waveform mining | [Questa One coverage acceleration: 50x faster](https://news.siemens.com/en-us/siemens-questa-one/) [V] | Trial against the existing regression at equal coverage |
| DFT, test | [TSO.ai: 25% average pattern reduction](https://www.synopsys.com/content/dam/synopsys/snug/snug-2024-synopsys-ceo-sassine-ghazi-keynote.pdf) [V], vendor internal estimate | Modus; no separate AI product reviewed | [Tessent through the Fuse agent](https://www.siemens.com/en-gb/products/fuse-eda-ai-system/agent/) | Measure pattern count at equal coverage |
| Synthesis, place and route | [DSO.ai: over 3x productivity, up to 15% lower power](https://www.synopsys.com/blogs/chip-design/synopsys-ai-eda-tools.html) [V] | [Cerebrus](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/soc-implementation-and-floorplanning/cerebrus-intelligent-chip-explorer.html), [Cerebrus AI Studio](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/soc-implementation-and-floorplanning/cadence-cerebrus-ai-studio.html); [InnoStack](https://community.cadence.com/cadence_blogs_8/b/artificial-intelligence/posts/reimagining-chip-design-from-spec-to-signoff-with-cadence-ai-super-agents) early | [Aprisa AI: 10x productivity](https://www.siemens.com/en-us/solutions/electronic-design-automation/eda-ai/) [V] | Budget for many parallel runs and licenses |
| Physical verification | IC Validator; no separate AI product reviewed | Pegasus; no separate AI product reviewed | [Calibre Vision AI: violations fixed in half the time](https://news.siemens.com/en-us/siemens-eda-ai-dac-2025/) [V] | Useful for early, dirty layouts |
| Cross-stage orchestration | AgentEngineer and Autopilot | [AgentStack](https://www.cadence.com/en_US/home/company/newsroom/press-releases/pr/2026/cadence-unveils-industrys-first-fully-autonomous-virtual.html), early | [Fuse EDA AI Agent](https://news.siemens.com/en-us/siemens-fuse-eda-ai-agent/), open to third-party tools through MCP | Do not let two orchestrators own the same flow |

Integration rule: vendor AI owns optimization inside its tool. The Bedrock layer owns cross-vendor search, triage and job control. Check each vendor agent's model location, retention and telemetry before use. Fuse offers [a fully air-gapped option or a hybrid one that routes model calls through a cloud](https://www.siemens.com/en-gb/products/fuse-eda-ai-system/agent/).

Capacity warning: optimizers such as DSO.ai and Cerebrus launch many implementation runs. Give them their own QOS, license cap and budget. Compare results by quality gained per license-hour.

## 11. Cost model for chip design

This section covers the EDA platform, plus an estimate of what a respin or a late chip costs (section 11.5). Section 13 covers the optional smart-manufacturing extension.

### 11.1 Basis

- US list prices for us-west-2, from [AWS public price lists](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/index.json) in December 2026: [EC2](https://aws.amazon.com/ec2/pricing/on-demand/), [PCS](https://aws.amazon.com/pcs/pricing/), [FSx for ONTAP](https://aws.amazon.com/fsx/netapp-ontap/pricing/), [FSx for Lustre](https://aws.amazon.com/fsx/lustre/pricing/), [S3](https://aws.amazon.com/s3/pricing/) and [Direct Connect](https://aws.amazon.com/directconnect/pricing/pay-as-you-go/). Unit rates are [V]. Hours and volumes are [A]. Costs are [E].
- Desktops run outside PCS as standalone login nodes (section 7.5), so they carry no PCS node fee.
- One month is 730 hours. No Savings Plan, private discount or tax. Lint, CDC and formal bug hunting are priced at On-Demand rates although they may run on Spot, so those lines are on the high side. AWS support is shown on its own line: Enterprise Support is [10% of monthly AWS charges up to $150,000, with a $5,000 minimum](https://aws.amazon.com/premiumsupport/pricing/) [V]. Other tables exclude it unless they say otherwise.
- These figures come from arithmetic on assumptions. They are not measured results.

### 11.2 Compute

| Workload | Instance | Instance-hours [A] | Effective $/hour [V], simulation blended [E] | Monthly cost [E] |
|---|---|---:|---:|---:|
| Simulation | m8a.4xlarge, 90% Spot | 4,454 | 0.492 | $2,190 |
| Lint, CDC, compile, coverage merge | r8a.4xlarge | 600 | 1.278 | $767 |
| Formal | r8a.8xlarge | 1,200 | 2.556 | $3,067 |
| Gate-level simulation, ATPG, equivalence | r8a.8xlarge | 800 | 2.556 | $2,045 |
| Synthesis, DFT insertion | m8azn.6xlarge | 500 | 2.478 | $1,239 |
| Place and route, extraction | x8aedz.6xlarge | 900 | 6.904 | $6,213 |
| STA | r8a.16xlarge | 500 | 5.112 | $2,556 |
| Power, IR drop | x8i.16xlarge | 250 | 7.003 | $1,751 |
| DRC, LVS | x8aedz.12xlarge | 300 | 13.807 | $4,142 |
| FPGA prototype | f2.6xlarge | 100 | 1.980 | $198 |
| Batch total | | 9,604 | | $24,168 |

Simulation hours: 53,000 core-hours a month [A], 14 usable slots per instance [A] at 85% occupancy [A], which gives 11.9 effective slots [E]. The Spot rate uses the 55% advisor saving [V]. Averages hide peaks: plan for about twice the implementation and signoff hours in a tape-out month [A].

### 11.3 Monthly platform cost

| Item | Quantity [A] | Monthly cost [E] |
|---|---|---:|
| Batch compute | Table 11.2 | $24,168 |
| Desktops and license servers | 45 desktops at 200 h on m8i.xlarge, 5 on g6.4xlarge, 3 m8i.large servers | $3,460 |
| PCS | Medium controller, accounting, 50 GB records, $0.08 node fee per batch instance-hour | $3,902 |
| FSx for ONTAP | Second-generation Multi-AZ: 10 TB SSD, 30 TB capacity pool, 1,536 MBps, 10 TB backup | $8,258 |
| FSx for Lustre | 24,000 GB SSD at 250 MB/s per TiB ($5,040); 24,000 metadata IOPS all charged ($1,320) | $6,360 |
| S3 | 50 TB Standard, 200 TB Glacier Instant Retrieval | $1,997 |
| Network | Two 10 Gbps Direct Connect ports, 5 TB out over Direct Connect | $3,387 |
| AI services | Planning allowance | $3,000 |
| Other AWS | 15% allowance: EBS, logs, dashboards, endpoints, security, requests, snapshots | $8,180 |
| AWS subtotal before support | | $62,712 |
| AWS Enterprise Support | 10% of AWS charges [V] | $6,271 |
| AWS total with support | | $68,984 |
| EDA licenses | Placeholder [A] | $375,000 |
| Total run cost | | $443,984 |


The license figure is a planning placeholder, equal to $100,000 per engineer per year [A]. It is not a vendor price. Replace it with contract data. PDK, IP, masks, shuttle runs, emulators, carrier circuits and staff are excluded.

Unit costs for one nightly regression of 6,000 tests and 1,500 core-hours:

| Case | Compute and PCS node fee [E] | Per 1,000 tests [E] |
|---|---:|---:|
| 90% Spot, 10% On-Demand | $72 | $12.01 |
| All On-Demand | $133 | $22.14 |
| License time at $5 per license-hour [A] | $7,500 | $1,250 |

At 150 licenses, 1,500 license-hours take 10 hours [E]. More servers will not shorten that. Shorter tests, better test selection or more licenses will.

What this shows:

- The marginal AWS cost of a nightly regression is small. Coverage per license-hour matters more than the instance price.
- Storage is a large AWS item. Deleting scratch and moving cold data to the ONTAP capacity pool are the first savings steps.
- A 10% improvement in license productivity is worth about $37,500 a month [E], about 1.5 times the whole batch compute bill of $24,168 [E].

### 11.4 Sensitivity

Change in monthly AWS cost from the baseline of $62,712 [E], excluding support and licenses unless stated.

| Change [A] | Effect | Monthly AWS change [E] | Versus baseline [E] |
|---|---|---:|---:|
| Simulation volume 3x | Needs 159,000 license-hours; 150 licenses supply 109,500 in a month, so more licenses are required | +$5,857 | +9% |
| No Spot capacity | Simulation at full On-Demand price | +$2,469 | +4% |
| Batch runtimes 25% longer | All batch hours scale | +$7,169 | +11% |
| Tape-out month | Physical and signoff hours double | +$17,041 | +27% |
| Scratch doubled | 48,000 GB and 48,000 metadata IOPS | +$7,314 | +12% |
| Egress 50 TB instead of 5 TB | Direct Connect rate | +$1,060 | +2% |
| 30% lower rate on On-Demand batch | Savings Plan or private terms; discount level is [A] | -$7,582 | -12% |
| License cost 10% higher | Not an AWS cost | +$37,500 in licenses | 60% of the AWS bill |


#### Budget check

The steady-month budget is $75,000 and the peak-month ceiling is $125,000 [A]. Both include support.

| Month | Workload [A] | AWS cost [E] | With support [E] | Limit [A] | Room left [E] |
|---|---|---:|---:|---:|---:|
| Steady | As modeled | $62,712 | $68,984 | $75,000 | $6,016 |
| Tape-out | Physical and signoff hours double | $79,753 | $87,729 | $125,000 | $37,271 |
| Heavy | Place-and-route slots 50% busy; signoff hours double | $88,748 | $97,623 | $125,000 | $27,377 |
| Full peak | All 8 slots busy all month; signoff hours double | $112,199 | $123,419 | $125,000 | $1,581 |

- **Place and route drives the peak.** The baseline uses 900 hours, only 15% of the time available on 8 parallel runs [E]. With support included, the steady budget is reached at about 27% use [E], if nothing else changes.
- **The full peak leaves little room.** It fits under the ceiling by about $1,581 [E]. Longer runtimes or extra scratch in the same month would exceed it.
- **Full year:** 9 steady months and 3 heavy months [A] cost about $913,723 with support [E]. A 10% contingency [A] brings this to about $1,005,095 [E], so plan for about $1 million [A].
- **Full year with front-loading:** the section 11.5 package raises the year to about $1.06 million with support [E], before extra licenses. This assumes the trial place-and-route months are separate from the 3 heavy months. To keep 10% on top, approve about $1.17 million [E].
- **Trial place-and-route months:** each costs about $112,625 with support, or $115,846 with doubled simulation in the same month [E]. Both are over the $75,000 steady budget and under the $125,000 ceiling, so they need peak approval.
- **Approval:** the platform owner requests the peak ceiling before each tape-out, heavy physical design or trial place-and-route month, and returns to $75,000 afterward [A].

Not included: licenses, and the on-premises cluster while both systems run. Replace the place-and-route hours with scheduler records from the last tape-out before committing to these limits.

Purchase plan: run 60-90 days on demand, then commit only to the stable floor with a Compute Savings Plan. Use [On-Demand Capacity Reservations](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-capacity-reservations.html) for tape-out months, knowing that [unused reserved capacity is billed](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/capacity-reservations-pricing-billing.html).

### 11.5 Respin and delay cost

This section puts a cost on the main justification in section 1. It is separate from the AWS budget. These are planning figures, not quotes. It covers two cases: the test chip on a shared shuttle, which is the plan (section 2.2), and a chip with its own full mask set, such as a later product. Foundries do not publish mask prices, so get a quote for your process and metal stack.

#### Inputs

| Input | Planning value | Basis |
|---|---|---|
| Shuttle area, 12 nm, for the 12-17 mm2 die | $0.5 million, including sample dies [A] | A broker lists [27,500 euros per mm2 as the standard 12 nm price in 2027](https://europractice-ic.com/schedules-prices-2027/) [V]. That is about $0.38-0.54 million at $1.15 per euro [A]. The broker asks for a special quote above 8 mm2. |
| Full mask set, 16/14 nm | $4 million; tested at $2 million and $10 million [A] | AMD's CTO gave [about $4 million in 2016](https://www.ece.ucdavis.edu/~bbaas/116/notes/Handout.photomasks.pdf) [V]. Other public estimates run from [$1.8 million](https://siliconanalysts.com/data/wafer-pricing) to [$10-18 million](https://www.nber.org/system/files/working_papers/w24553/w24553.pdf) [V]. |
| Masks changed by a metal fix | 40% of the set cost [A] | Depends on how many metal layers change |
| Delay | 18 weeks for a metal fix, 31 for a full respin, 43 for a shuttle respin [E] | Planning case in section 3.4. The first two are delays to production release. The shuttle figure is the delay to validated silicon: new parts at week 62 instead of week 19, including an 8-week wait for the next run [A]. |
| Engineers kept on the fix | 15 for a metal fix, 25 for a full or shuttle respin [A] | $25,000 per engineer a month, fully loaded [A] |
| Wafers | 25 at [about $5,500](https://siliconanalysts.com/data/wafer-pricing) [V]; half price for held wafers [A] | Industry estimate, not a foundry price |
| Assembly, test and requalification | $0.5 million for a metal fix, $0.75 million for a full respin, $0.25 million for a shuttle respin with no requalification [A] | Replace with quotes |
| Product | $100 million lifetime revenue, 50% gross margin, 48-month life [A] | Example only. The test chip itself is not for sale, so this is the product that depends on it. |

#### Cost of one respin

| Cost item [E] | Test chip on a shuttle, any fix | Dedicated masks, metal fix | Dedicated masks, full respin |
|---|---:|---:|---:|
| New masks or shuttle area | $0.5 million | $1.6 million | $4.0 million |
| Wafers | Included | $0.1 million | $0.1 million |
| Assembly, test and requalification | $0.25 million | $0.5 million | $0.8 million |
| Engineering during the delay | $6.2 million | $1.6 million | $4.5 million |
| AWS platform during the delay, steady rate | $0.7 million | $0.3 million | $0.5 million |
| **Direct cost** | $7.6 million | $4.0 million | $9.9 million |
| Lost gross profit, low | Not counted | $4.3 million | $7.5 million |
| Lost gross profit, high | Not counted | $12.2 million | $20.1 million |
| **Total with delay** | $7.6 million, direct only | $8.3 million to $16.2 million | $17.3 million to $30.0 million |


**Range for the shuttle case:** the table keeps all 25 engineers and the platform on the fix for the full 43 weeks. If they move to other work during the 8-week wait and the 19 weeks of manufacturing, the direct cost falls to about $3.3 million [E]. Engineering time, not the shuttle, is the largest cost either way. No lost profit is shown, because the test chip is not for sale. If a product launch depends on it, add the cost of that delay.

The delay cost has two values because no single model fits every market:

- **Low:** each month of delay loses an average month of profit.
- **High:** the market window does not move. Sales rise to a peak and then fall, so a late product never catches up. This is a [published late-launch model](https://www.electronicdesign.com/news/products/article/21793037/missing-your-schedule-can-cost-you-plentyeven-billions) from the 1990s. It suits fast-moving markets, and it can overstate the loss elsewhere.

EDA licenses extended during the delay, contract penalties and lost customers are not included, so the real cost could be higher.

#### Effect of the mask price

This applies to dedicated masks only.

| Full mask set [A] | Metal fix, direct cost [E] | Full respin, direct cost [E] |
|---:|---:|---:|
| $2 million | $3.2 million | $7.9 million |
| $4 million | $4.0 million | $9.9 million |
| $10 million | $6.4 million | $15.9 million |


#### What front-loading costs

| Front-loading package [A] | Added cost [E] |
|---|---:|
| Double the simulation volume for 6 months, with support | $19,328 |
| Run all 8 place-and-route slots all month for 3 months, instead of the steady 900 hours, with support. Signoff stays at the steady level. | $130,924 |
| 10% more license spend for 6 months, because doubled simulation would use about 97% of the 150 licenses | $225,000 |
| **Total** | **$375,251** |


**Timing.** Trial place and route starts early enough to finish before RTL freeze. For a 3-month push that means about week 18, 5 weeks earlier than the baseline plan in section 3.3 [A]. Do not double the simulation in a full-peak month: together they would reach about $126,640 [E], over the $125,000 ceiling. Section 11.4 shows the effect on the full-year budget.

**Doubled simulation does not fit in one night.** The nightly set takes 10 hours on 150 licenses [E]. A doubled set would take 20 hours, or about 18 with 10% more licenses [E].

| Choice | Result | Cost |
|---|---|---|
| **Spread the added tests (recommended)** | The 6,000-test set still finishes by 07:00. The added tests run at low priority during the day and week. Total use is about 88% of 165 licenses [E]. | In the table above, assuming 10% more spend buys 15 more licenses [A] |
| Finish everything overnight | Both sets finish in 10 hours | Needs about 300 licenses [E]. Not in the package; get a vendor quote. |

Doubled weekend tests would run about 61 hours on 165 licenses [E], so part of that set also moves into the week. Little license time is left for engineers' own debug runs, so watch license wait and cut low-value tests first.

Compare the $375,251 with the cost of a respin:

| If front-loading avoids | It breaks even when it lowers the chance of that event by [E] |
|---|---:|
| A shuttle respin, team kept on it throughout | 5 percentage points |
| A shuttle respin, team moved to other work during waits | 11 percentage points |
| A metal fix with dedicated masks, direct cost only | 9 percentage points |
| A full respin with dedicated masks, direct cost only | 4 percentage points |
| A full respin with dedicated masks, with the low delay cost | 2 percentage points |

What this shows:

- **Delay usually costs more than masks.** For this example product, that holds for both kinds of respin with dedicated masks, even with the low delay value [E].
- **Front-loading can pay back with a fairly small improvement.** The package excludes extra engineering time, which raises the break-even. This is a break-even test, not a forecast. The spec has no data showing how much extra compute lowers respin risk.
- **More compute is not enough.** It helps only if the added runs target coverage gaps, and if engineers have time to act on the results. Track escaped bugs and coverage, not core-hours.
- **The case is weaker for a shuttle test chip alone.** It needs a larger drop in respin risk to pay back. It is stronger when a product with its own masks depends on the result.

## 12. Optional smart-manufacturing extension

### 12.1 Scope and fit

This section covers six use cases for a fab, test floor or assembly site: equipment connectivity, edge computing, MES integration, process optimization, digital twins, and vision-based defect detection.

| Who you are | Start with | Leave for later |
|---|---|---|
| Fabless team (our planning case) | Test and yield data from the foundry and test house: section 12.7 steps 1-3 and wafer-map classification in section 12.9 | Equipment connectivity, MES, digital twin |
| Test or assembly site | Connectivity, edge, vision inspection | Run-to-run control |
| Fab owner | All six, in the order of section 12.11 | None |

Four design rules apply throughout:

1. The cloud advises. Equipment control, interlocks and recipe changes stay on-site, in the systems that own them today.
2. Production continues when the AWS link is down.
3. Every record carries lot, wafer, tool, chamber, recipe and time. Die ID is added for test and images. Agree on these keys before collecting data.
4. "EDA" also means Equipment Data Acquisition in fabs. This section writes "Interface A" for that meaning.

Steps, owners and thresholds below are design proposals. Durations and thresholds are [A]. Section 13 estimates the cost, separately from the chip-design costs in section 11. Section 12.12 lists the AWS services used.

### 12.2 Architecture

```mermaid
flowchart TB
  CAM["Inspection<br/>cameras"] --> VIS
  TOOL["Process and<br/>test tools"] -->|"SECS/GEM"| HOST
  PLC["Facilities<br/>and PLCs"]
  VIS -->|"hold request"| MES
  HOST <--> MES
  MES -->|"lot events"| BUS
  subgraph SITE["Factory systems"]
    VIS["Edge vision<br/>model"]
    HOST["Equipment host"]
    MES["MES"]
    ADP["Protocol adapter"]
    EDGE["Edge gateway<br/>Greengrass V2<br/>SiteWise Edge"]
  end
  VIS -->|"results<br/>and images"| EDGE
  HOST -->|"copy of events"| ADP
  TOOL -->|"Interface A"| ADP
  ADP -->|"MQTT"| EDGE
  PLC -->|"OPC UA"| EDGE
  subgraph AWS["AWS account&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    BUS["EventBridge<br/>or MSK"]
    SW["IoT SiteWise"]
    LAKE["S3 data lake<br/>Lake Formation"]
    TWIN["IoT TwinMaker"]
    ML["SageMaker AI"]
    GRAF["Managed<br/>Grafana"]
    APR["Approval step<br/>Step Functions"]
    PUB["Signed model<br/>published"]
  end
  BUS --> LAKE
  EDGE -->|"traces and files"| LAKE
  EDGE -->|"readings"| SW
  SW --> LAKE
  SW --> TWIN
  TWIN --> GRAF
  LAKE --> ML
  LAKE --> DES["DFT and design team<br/>approved yield tables"]
  ML -->|"advice"| APR
  ML --> PUB
  APR -->|"review task or<br/>hold request"| MES2["Back to MES"]
  PUB -->|"through<br/>Greengrass"| VIS2["Back to edge<br/>vision model"]
  classDef work fill:#dbeafe,stroke:#2563eb,color:#111827
  classDef store fill:#dcfce7,stroke:#15803d,color:#111827
  classDef gate fill:#fef3c7,stroke:#b45309,color:#111827
  classDef ai fill:#ede9fe,stroke:#7c3aed,color:#111827
  classDef ext fill:#f3f4f6,stroke:#4b5563,color:#111827
  class HOST,ADP,EDGE,MES,SW,BUS,TWIN,GRAF,MES2 work
  class LAKE store
  class VIS,ML,PUB,VIS2 ai
  class APR gate
  class TOOL,PLC,CAM,DES ext
  style SITE fill:#fafafa,stroke:#9ca3af,color:#111827
  style AWS fill:#fafafa,stroke:#9ca3af,color:#111827
```

### 12.3 Use case: industrial protocols

| Protocol | What it does | Use it for | Path to AWS |
|---|---|---|---|
| SECS/GEM | [Host-to-tool messages, events, alarms, recipes and remote commands](https://discover.semi.org/rs/320-QBB-055/images/2025-12-10-STANDARDS-SUITE-OVERVIEW-WHITE-PAPER-v14.pdf). E5 defines messages, E30 behavior, E37 transport over TCP/IP, and E4 serial. | Lot start and end, alarms, recipe name, summary values | No native SiteWise support in the sources reviewed. An adapter publishes [MQTT, REST or OPC UA](https://www.secsandgem.com/TransSECSIOT). |
| GEM300 | [Jobs, carriers and substrate tracking](https://www.secsandgem.com/secs-gem): E40, E87, E90, E94 | Wafer-level traceability in 300 mm fabs | Same adapter as SECS/GEM |
| Interface A | [High-rate data collection for several clients, with no equipment control](https://discover.semi.org/rs/320-QBB-055/images/2025-12-10-STANDARDS-SUITE-OVERVIEW-WHITE-PAPER-v14.pdf) | Sensor traces for fault detection and virtual metrology | Adapter to MQTT, Kinesis Data Streams or files in S3 |
| OPC UA | Structured tags from PLCs, facilities and newer tools | Pumps, chillers, gas, power, assembly lines | [SiteWise Edge collector](https://docs.aws.amazon.com/greengrass/v2/developerguide/iotsitewise-opcua-collector-component.html), [up to 100 servers per gateway](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/what-is-sitewise.html) [V] |
| MQTT | Light publish and subscribe messaging | The common format inside the site | [SiteWise Edge V3 gateway](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/gw-destinations.html), or IoT Core |

A tool usually has [one SECS/GEM host connection](https://www.secsandgem.com/secs-gem), and it is under change control. Copy events from the host. Do not connect a second client to the tool.

| Step | Action | AWS services | Owner | Done when |
|---|---|---|---|---|
| 1 | List tools, protocols, tag names, data rates and current host software. Rank by yield impact. | None | Equipment engineering | Every pilot tool has an owner and a data list |
| 2 | Define the common event format, units, clock source and ID keys | Glue Data Catalog and Glue Schema Registry | Data architect | MES, equipment and yield teams sign it |
| 3 | Install the SECS/GEM adapter in listen-only mode, fed by the host | Greengrass V2 component, or a partner adapter beside it | Automation engineer | No added host timeouts in 2 weeks |
| 4 | Add OPC UA sources with signing, encryption and trusted certificates | SiteWise Edge, Secrets Manager | Automation engineer | Unsigned connections are refused |
| 5 | Add other PLC protocols where needed | [Shop Floor Connectivity](https://github.com/awslabs/industrial-shopfloor-connect), open source: Modbus TCP, Siemens S7, SQL and others | Automation engineer | One data path per tag |
| 6 | Route data: readings to SiteWise, high-rate traces and files to S3 | SiteWise, Kinesis Data Streams, Amazon Data Firehose, S3 | Data engineer | Counts match at tool, edge and lake |
| 7 | Model assets: site, area, tool, chamber, sensor | SiteWise asset models | Equipment and data teams | A new tool is added from a template |

### 12.4 Use case: edge computing

| Workload | Where it runs | Response target [A] | If the AWS link fails |
|---|---|---|---|
| Interlocks and tool control | Tool controller | Set by the tool vendor | No effect |
| Fault detection that requests a hold | On-site | Under 1 second | Keeps running |
| Vision pass or fail | Edge GPU | Under 1 second per image | Keeps running; images queue |
| MES transactions | On-site, or Outposts | Under 2 seconds | Keeps running if hosted on-site |
| Virtual metrology advice | On-site if used per wafer, otherwise cloud | Before the next wafer or lot | Falls back to physical measurement |
| Training, yield analysis, digital twin | AWS Region | Minutes to hours | Waits |

AWS makes the same split: equipment and controllers are [latency sensitive and remain on-premises, with Outposts as an option for nearby applications](https://aws.amazon.com/blogs/industries/accelerate-semiconductor-fab-transformation-with-aws/).

#### Models at the edge

These are small, task-specific models, not large language models. The candidate models are starting points [A]. Choose the final one by testing on later lots.

| Model | Input | Candidate models [A] | Edge hardware [A] | What it may do | If the model fails or is unsure |
|---|---|---|---|---|---|
| Fault detection and classification | Sensor traces and alarms from one tool run | Statistical limits first, then gradient-boosted trees, isolation forest or a small autoencoder | Gateway CPU | Request a hold. Only the on-site system stops a tool. | Fixed statistical limits stay active |
| Vision inspection | Camera images of wafers, bumps, wires and marks | Object detection or segmentation network; anomaly detection for rare defects | Edge GPU | Pass, reject or send to review | Image goes to a person |
| Virtual metrology, when used per wafer | Tool traces plus measured wafers | Partial least squares, gradient-boosted trees or a small neural network | Gateway CPU | Advise which wafers to measure | Physical measurement |

All three are trained in AWS with SageMaker AI and deployed through Greengrass as versioned components. Each runs in shadow mode before its output is used. Interlocks, tool control and MES transactions use no model. Sections 12.7 and 12.9 give the training steps.

#### Steps

| Step | Action | AWS services | Owner | Done when |
|---|---|---|---|---|
| 1 | Size gateways for data rate, models and outage buffer | Industrial PCs, plus a GPU for vision. Greengrass [nucleus lite](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/iot.html) for small devices. | OT engineer | Buffer covers a 72-hour outage [A] |
| 2 | Place gateways in the industrial DMZ, between plant and business networks | Direct Connect or VPN, interface endpoints | OT and network security | Firewall allows outbound TLS only |
| 3 | Install the runtime and give each device its own identity | Greengrass V2, IoT Core, KMS | Platform team | No shared keys or long-lived access keys |
| 4 | Buffer to disk and set export priority | [Greengrass stream manager](https://docs.aws.amazon.com/greengrass/v2/developerguide/manage-data-streams.html) to S3, Kinesis Data Streams or SiteWise | Platform team | Cable-pull test loses no records |
| 5 | Deploy data filters and models as versioned components | Greengrass deployments, ECR, S3 | ML and platform teams | Roll back works on one line first |
| 6 | Monitor gateway health, buffer depth and clock drift | CloudWatch, IoT Device Management | Operations | Alerts reach the on-call owner |

When its disk buffer is full, a SiteWise Edge gateway [discards the oldest data](https://docs.aws.amazon.com/wellarchitected/latest/iot-lens/failure-management.html). Size the buffer for the longest outage you accept, and alert at 70% full [A].

OT security: divide the network into [zones and conduits, following ISA/IEC 62443](https://docs.aws.amazon.com/pdfs/prescriptive-guidance/latest/security-reference-architecture-iot/security-reference-architecture-iot.pdf). Use a data diode where policy requires one-way flow. Keep the manufacturing account separate from the chip-design account. Only approved yield tables cross between them.

### 12.5 Use case: MES integration

The MES stays the system of record for lots, routes, holds and recipes. AWS adds context and analytics around it.

| Option | When it fits | AWS services | Main risk |
|---|---|---|---|
| A. Keep the current MES and publish events (default) | A working MES exists | API Gateway, Lambda, SQS, EventBridge, or MSK for high volume | Old interfaces need a vendor adapter |
| B. Commercial MES on AWS | Replacement is already planned | EKS, RDS and S3. Example: [Critical Manufacturing MES on EKS with an on-site automation manager](https://docs.aws.amazon.com/solutions/deploying-critical-manufacturing-mes-on-aws/) | Cutover risk; needs local survival mode |
| C. Custom MES services | Unusual process, strong software team | [AWS microservice MES guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/mes-on-aws/iiot.html): containers, managed databases and Outposts | High build and support effort |

| Step | Action | AWS services | Owner | Done when |
|---|---|---|---|---|
| 1 | Map MES transactions: track-in, track-out, hold, release, rework, scrap | None | MES owner | Event list is agreed |
| 2 | Publish a copy of each event with a unique event ID | EventBridge or MSK, SQS for retry | MES and integration teams | Repeated events do not create duplicates |
| 3 | Join lot events with tool data by tool, chamber and time | Glue, Athena, S3 tables in Iceberg format | Data engineer | 99% of traces match a lot and wafer |
| 4 | Build lot and wafer genealogy, including rework and split lots | S3 and Athena. Add Neptune only if genealogy queries become slow. | Data engineer | A failed die traces to tool, chamber and recipe |
| 5 | Return advice as a review task or hold request. The MES validates and applies it. | API Gateway, Step Functions, SQS | MES owner | Every request has a user, reason and result |
| 6 | Test link loss, replay and month-end load | Fault Injection Service for the cloud side | MES and operations | No lost or duplicate lot moves |

#### Analytics on MES data

MES data shows where lots wait, why they are held and what they lose. AWS keeps the long history and joins it with tool, metrology and test data. Live dispatch and lot status stay in the MES, so an hourly refresh is enough [A].

Three inputs are needed beyond the lot events in step 1:

- **Tool state changes**, using the six SEMI E10 states and a reason code.
- **Route data:** step order, standard process time and queue-time limits.
- **Lot plan:** product, priority and due date.

| Question | Measure | How to calculate it | First action |
|---|---|---|---|
| Where do lots wait? | Queue time by step and tool group | Track-in time minus the previous track-out time. This includes transport and holds, so show hold time separately. | Rank the tool groups. Start with the largest. |
| How far is the line from its best case? | [X-factor](https://www.semi.org/en/blogs/where-fab-cycle-time-really-goes-scheduling-around-the-bottleneck-tools-in-high-mix-wafer-fabs) | Cycle time divided by raw process time. At 4, a lot waits three hours for every hour of processing. | Set a goal for each product |
| Is work piling up? | WIP by step and age; [WIP turns](https://www.inficon.com/media/11262/download/FabTimeNewsletter1.06.pdf?v=1) | Turns are the moves in a period divided by WIP at its start | Review steps where turns are falling |
| Which lots risk a queue-time limit? | Lots over, or within 20% of, the limit [A] | Time since track-out, compared with the route limit | Study where limits are missed. Live alarms stay in the MES. |
| What do holds cost? | Hold hours and count by reason and owner | Release time minus hold time | Fix the most expensive reason first |
| Where are wafers lost? | Scrap, rework rate and line yield | Wafers scrapped or reworked divided by wafers processed, by step and tool. Line yield is good wafers out divided by wafers started. | Open an engineering review |
| Is the bottleneck tool losing time? | [E10 state hours and E79 equipment efficiency](https://www.semi.org/en/blogs/where-fab-cycle-time-really-goes-scheduling-around-the-bottleneck-tools-in-high-mix-wafer-fabs) | Hours in each state, by reason. Separate "no product" from "no operator". | Feed the tool, or plan its downtime |
| Will the lot ship on time? | Forecast finish against due date | Remaining steps multiplied by recent cycle time for each step | Tell planning early |
| Which tool do bad lots share? | Low-yield rate by tool and chamber | Join genealogy with test results. Compare against lots that used other tools. | Confirm with an experiment (section 12.7) |

Data path: EventBridge sends events to [Firehose](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-targets.html), which [writes them to Iceberg tables in S3](https://docs.aws.amazon.com/firehose/latest/dev/apache-iceberg-destination.html). Glue builds the tables below every hour. Athena queries them and Quick Sight shows them. This follows AWS's own [MES analytics guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/mes-on-aws/data-analytics.html), which treats a Redshift data warehouse as optional. Leave Redshift out until Athena is measurably too slow.

| Table | One row for each | Main fields |
|---|---|---|
| Raw MES events | Event, never changed | Event ID, type, MES time, arrival time |
| Lot step history | Lot and step visit. A rework visit gets its own row. | Lot, product, step, visit number, tool, chamber, recipe, queue start, track-in, track-out, hold hours, wafers in and out |
| Tool state history | Tool and state period | Tool, E10 state, reason, start, end |
| WIP snapshot | Lot and hour | Lot, step, status, age, priority, due date |
| Lot genealogy | Parent and child lot | Split, merge, wafer list, time |

| Step | Action | AWS services | Owner | Done when |
|---|---|---|---|---|
| 1 | Agree one definition for each measure, including how holds, rework and engineering lots count | Glue Data Catalog | MES owner and industrial engineering | Definitions are signed |
| 2 | Load events and at least 90 days of MES history | EventBridge, Firehose, S3, Glue | Data engineer | Daily lot moves match the MES |
| 3 | Build the tables. Remove repeats by event ID and use MES time, not arrival time. | Glue, Athena | Data engineer | A late or repeated event does not change the result |
| 4 | Compare with the fab's current reports | Athena | Industrial engineering | Cycle time and WIP agree within 1% for 4 weeks [A] |
| 5 | Publish three dashboards: line flow, bottleneck tools, holds and losses | AWS Quick Sight, Lake Formation | Operations manager | Used in the daily production meeting |
| 6 | Send a daily exception list: aging lots, repeat holds, falling turns | Lambda, SNS | Operations manager | Each item has an owner |
| 7 | Forecast finish dates with a model only if the simple method above falls short | SageMaker AI | ML engineer | It beats the simple method on later lots |

Three mistakes to avoid:

- **Reporting only finished lots.** This hides stuck lots. Always show WIP age beside cycle time.
- **Chasing equipment efficiency on every tool.** A tool that is not the bottleneck should sit idle at times. Use the measure at the bottleneck first.
- **Treating a shared tool as proof.** Lots that share a tool often share a product, recipe or week too. Compare like with like.

Cost: hourly Glue jobs at 2 DPUs for 5 minutes use about 122 DPU-hours a month [E], within the 300 allowed for the pilot in section 13.2. Section 13 totals do not change. Confirm the job time in the pilot.

A fabless team usually sees only lot status and ship dates from its foundry [A]. It can still track aging lots and on-time delivery. The other measures need the fab's own MES data.

### 12.6 Shared data foundation

| Step | Action | AWS services | Done when |
|---|---|---|---|
| 1 | Land raw files unchanged, with source and arrival time | S3, Transfer Family or DataSync | Any table can be rebuilt from raw |
| 2 | Convert to tables by lot, wafer, die, tool and date | Glue, Iceberg tables on S3 | Row counts reconcile |
| 3 | Apply access by customer, product and classification | [Lake Formation tags](https://docs.aws.amazon.com/lake-formation/latest/dg/tag-based-access-control.html), KMS | One customer cannot see another's lots |
| 4 | Publish approved data sets and dashboards | Athena, AWS Quick Sight, Managed Grafana | Each data set has an owner and quality rules |

Lake Formation fine-grained rules [are not enforced through the S3 Tables Iceberg REST path](https://docs.aws.amazon.com/prescriptive-guidance/latest/apache-iceberg-on-aws/governance.html). Block that path for restricted data.

### 12.7 Use case: advanced manufacturing optimization

The first table lists the techniques and what each may do. The second gives the order of work.

| Technique | Question it answers | Data needed | AWS services | Action allowed |
|---|---|---|---|---|
| Statistical process control (SPC) | Is the process drifting? | Metrology by lot and tool | Athena, Lambda, AWS Quick Sight. Keep the fab's SPC system as the master. | Alert, then hold request |
| Fault detection and classification (FDC) | Is this tool run abnormal, and why? | Sensor traces, alarms | SageMaker AI for training, Greengrass for inference | Hold request; tool stop only by the on-site system |
| Virtual metrology | What would the measurement be for wafers we did not measure? | [Tool traces plus measured wafers](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/12955/1295526/Advanced-process-control-by-machine-learning-based-virtual-metrology-for/10.1117/12.3009796) | SageMaker AI, MLflow for model versions | Choose which wafers to measure |
| Run-to-run (R2R) control | What setting should the next lot use? | Metrology, recipe, tool state | SageMaker AI for tuning studies. The controller stays on-site. | Engineer approves a change to the on-site controller |
| Predictive maintenance | Which pump or motor will fail soon? | Vibration, current, temperature | SiteWise anomaly detection or SageMaker AI | Maintenance work order |
| Equipment effectiveness (OEE) | Where are we losing capacity? | Tool states, counts, scrap | SiteWise metrics and Managed Grafana for live views. Section 12.5 covers history; use one definition for both. | Improvement action |
| Scheduling and dispatch | Which lot should run next? | Queue, setup, due date | AWS Batch with a solver | Suggested list to MES dispatch |
| Yield analysis | Which step or tool explains the loss? | Test, metrology, genealogy | Athena, SageMaker AI | Engineering experiment |

| Step | Action | AWS services | Owner | Done when |
|---|---|---|---|---|
| 1 | Pick one loss with a known cost and a named owner | None | Fab or product manager | Baseline agreed for 90 days |
| 2 | Load test (STDF), metrology and genealogy data | S3, Glue, Athena | Data engineer | Keys match on 99% of wafers |
| 3 | Find the largest yield losses by tool, chamber, product and block | Athena, AWS Quick Sight, SageMaker AI | Yield engineer | Top 3 losses explain most of the gap |
| 4 | Set SPC and simple rules first | Lambda, SNS | Process engineer | False alarms stay below the agreed limit |
| 5 | Train a model only where rules fall short. Split data by time and lot, never at random. | SageMaker AI, MLflow | ML engineer | It beats the simple rule on later lots |
| 6 | Run in shadow mode beside current practice | Greengrass or a SageMaker endpoint | Process engineer | 4 weeks or 100 lots with no unsafe advice |
| 7 | Allow advice, with human approval in the MES | API Gateway, Step Functions | Process owner | Approval and outcome are logged |
| 8 | Watch drift. Retrain after maintenance, recipe or product changes. | CloudWatch, [open-source monitoring with MLflow and Evidently](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor-availability-change.html) | ML engineer | Model falls back to physical measurement when unsure |

Two limits matter for predictive maintenance:

- SiteWise native anomaly detection targets [fixed equipment with limited variability, such as pumps, compressors and motors](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/sitewise-anomaly-detection.html). That suits vacuum pumps and chillers. Use a custom model for etch or deposition chambers, where recipes change often.
- AWS announced it for [N. Virginia, Ireland and Sydney](https://aws.amazon.com/about-aws/whats-new/2025/09/aws-iot-sitewise-retraining-anomaly-detection-models/), not Oregon. Confirm current Regions. Until then, use SageMaker AI in us-west-2.

A virtual metrology bias can hide a real shift, so always keep a physical measurement sample.

### 12.8 Use case: digital twin

Choose the twin by the decision it supports.

| Level | What it shows | Example decision | AWS services |
|---|---|---|---|
| 1. Status twin | Live state and history on a tool or floor view | Where to send a technician | TwinMaker, SiteWise, Managed Grafana |
| 2. Context twin | Links among tool, chamber, lot, alarm and work order | What else is affected by this fault | [TwinMaker knowledge graph](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/what-is-twinmaker.html), Athena connector |
| 3. Predictive twin | Expected behavior beside actual behavior | Service now or after this lot | Level 2 plus SageMaker AI |
| 4. Simulation twin | What-if results for flow or physics | Add a tool or change dispatch rules | Commercial or open-source simulator on AWS Batch or EC2. TwinMaker displays results; it is not the simulator. |

| Step | Action | AWS services | Owner | Done when |
|---|---|---|---|---|
| 1 | Name one decision, one tool group and its users | None | Operations manager | Expected benefit is written down |
| 2 | Clean asset names and hierarchy | SiteWise | Equipment engineering | Every tool and chamber has one ID |
| 3 | Create the workspace and sync assets | TwinMaker, S3, IAM | Platform team | Sync runs without manual edits |
| 4 | Connect lots, alarms and maintenance records | TwinMaker connectors through Lambda or Athena | Data engineer | A user moves from alarm to affected lots |
| 5 | Add a 3D view only where location helps | TwinMaker scenes, simplified CAD in S3 | Equipment engineering | Technicians use it in a real task |
| 6 | Publish dashboards with single sign-on | Managed Grafana, IAM Identity Center | Platform team | Access matches user role |
| 7 | Add predictions or simulation and compare with real outcomes | SageMaker AI, AWS Batch | ML and industrial engineering | Error is within the agreed limit for 4 weeks |

TwinMaker is offered in us-west-2 with [private endpoints](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/vpc-interface-endpoints.html). Tool CAD is often vendor-confidential, so get approval before upload. Managed Grafana [has no asset-level access control for SiteWise](https://docs.aws.amazon.com/iot-sitewise/latest/appguide/iotsitewise-monitor-availability-change.html). Use separate workspaces per customer.

### 12.9 Use case: computer vision for defect detection

| Inspection type | Input | Model type | Runs where |
|---|---|---|---|
| Wafer-map patterns | Test result map per wafer | Image classification | Region, in batch |
| Defect review images | Microscope or SEM images from review tools | Classification | Region or edge |
| Surface and package inspection | Camera images of wafers, bumps, wires, marks | Detection or segmentation | Edge |
| New or rare defects | Mostly good images | Anomaly detection | Edge, with human review |

Start with wafer maps. They need no new cameras, and a fabless team may already receive the data.

| Step | Action | AWS services | Owner | Done when |
|---|---|---|---|---|
| 1 | Define defect classes, smallest defect, and the cost of a miss versus a false alarm | None | Quality engineer | Limits are signed |
| 2 | Fix lighting, focus and image format. Collect images with lot, wafer and die IDs. | Greengrass, S3 | Inspection engineer | Repeat images of one part agree |
| 3 | Label with two reviewers and settle disagreements | Partner or open-source labeling tool, S3 | Quality engineer | Reviewer agreement is 95% or better |
| 4 | Split by lot and time. Keep a locked test set. | S3 versioning, SageMaker AI | ML engineer | No lot appears in two sets |
| 5 | Train a baseline, then tune | SageMaker AI, JumpStart or [AWS Marketplace defect models](https://aws.amazon.com/blogs/machine-learning/train-custom-computer-vision-defect-detection-model-using-amazon-sagemaker/) | ML engineer | Recall is reported per defect class |
| 6 | Package, sign and deploy to one station | ECR, AWS Signer, Greengrass | Platform team | Response target met on real hardware |
| 7 | Run in shadow mode against human inspection | Edge station, S3 | Quality engineer | 0 missed critical defects in 4 weeks |
| 8 | Go live. Uncertain images go to a person. | MES review queue, SQS, Step Functions | Quality owner | Every reject can be explained and replayed |
| 9 | Retrain on reviewed errors and new defect types | SageMaker Pipelines, Model Registry | ML engineer | New model beats the old one on the locked set |

Accuracy alone misleads. In the public WM-811K wafer-map set, [85% of labeled maps show no pattern and 0.09% are near-full failures](https://pmc.ncbi.nlm.nih.gov/articles/PMC9960339/). A model that always answers "none" would score 85% and find nothing. Use recall per class, plus false alarms per 1,000 good units.

AWS publishes two starting points: a [wafer inspection pattern with S3, Lambda and SageMaker](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/electronics-hpc/wafer-inspection-with-machine-learning-architecture.md), and the open-source [Defect Detection Application](https://github.com/awslabs/DefectDetectionApplication), which runs on Greengrass at the edge. The second uses Ground Truth for labeling in its documented flow. [Ground Truth is closed to new customers](https://docs.aws.amazon.com/sagemaker/latest/dg/sms.html), so test its import path for labels or models first.

### 12.10 Metrics

| Use case | Progress metric | Target [A] | Business result |
|---|---|---|---|
| Protocols | Pilot tools connected; records matched from tool to lake | 100%; 99.9% | Less manual data collection |
| Edge | Data lost in a 72-hour link test | 0 records | No production stop from cloud faults |
| MES | Traces joined to lot and wafer; duplicate events | 99%; 0 | Faster root-cause analysis |
| MES analytics | Difference from fab cycle-time and WIP reports; exceptions with an owner | Under 1%; 100% | Shorter cycle time, fewer hold hours, less scrap |
| Optimization | Advice accepted; false alarms per tool per week | Over 70%; under 2 | Yield, scrap, cycle time, unplanned downtime |
| Digital twin | Weekly active users; time from alarm to cause | 80% of target users; 30% faster | Shorter repairs |
| Vision | Recall per critical class; false rejects | 99% or better; under 2% | Fewer escapes, less manual review |

Measure business results against the 90-day baseline. Report no benefit until a comparison period or a matched tool group confirms it.

### 12.11 Rollout

| Phase | Duration [A] | Scope | Gate to continue |
|---|---|---|---|
| 0. Prepare | 4-6 weeks | Data rights, keys, security review, one loss selected | Fab, MES vendor and customer approve data use |
| 1. Data first | 6-8 weeks | Test, yield and genealogy data; wafer-map classification | Top yield loss is explained by joined data |
| 2. Connect | 8-12 weeks | 3-5 tools through SECS/GEM and OPC UA; edge gateways; MES events and first MES dashboards | Link-loss test passes; no effect on the host |
| 3. Advise | 12-16 weeks | SPC, FDC, predictive maintenance; one vision station; all in shadow mode | Metrics in section 12.10 met for 4 weeks |
| 4. Scale | 3-6 months | More tools; virtual metrology; level 1-2 digital twin | Benefit confirmed against baseline |

Phases 0 to 3 take about 30 to 42 weeks in sequence [A]. A fabless team can stop after phase 1.

### 12.12 AWS services used in this section

The extension uses 35 AWS services, plus 6 that apply only under a stated condition. No single use case needs them all. A fabless team that stops after phase 1 needs only a small part: S3, Transfer Family or DataSync, Glue, Athena, Lake Formation, Quick Sight and SageMaker AI, plus the shared security services. Appendix E lists every service in the full design.

| Service | What it does here | Used in |
|---|---|---|
| **Factory edge and IoT** | | |
| AWS IoT Greengrass V2 | Runs data collection, buffering and models on factory gateways | 12.3, 12.4, 12.7, 12.9 |
| AWS IoT SiteWise, including SiteWise Edge | Collects OPC UA data, models tools and chambers, and stores readings | 12.3, 12.4, 12.7, 12.8 |
| AWS IoT Core | Gives each device an identity and routes MQTT messages | 12.3, 12.4 |
| AWS IoT Device Management | Tracks and maintains the gateway fleet | 12.4 |
| AWS IoT TwinMaker | Builds the digital twin from assets, lots, alarms and maintenance records | 12.8 |
| Amazon ECR | Stores versioned edge applications and vision models | 12.4, 12.9 |
| **MES integration and approvals** | | |
| Amazon API Gateway | Controlled entry point between the MES and AWS | 12.5, 12.7 |
| Amazon EventBridge | Routes lot events from the MES | 12.5 |
| Amazon SQS | Holds events for retry, and hold requests and review tasks | 12.5, 12.9 |
| AWS Step Functions | Runs approval steps before advice reaches the MES | 12.5, 12.7, 12.9 |
| AWS Lambda | Runs data rules and connectors | 12.5, 12.7, 12.8 |
| Amazon SNS | Sends process-control alerts and the daily MES exception list | 12.5, 12.7 |
| **Data and dashboards** | | |
| Amazon S3 | Holds the data lake: raw files, traces, images and tables | 12.3 to 12.9 |
| Amazon Kinesis Data Streams | Streams high-rate sensor traces | 12.3, 12.4 |
| Amazon Data Firehose | Delivers sensor streams and MES events to S3 | 12.3, 12.5 |
| AWS Transfer Family | Receives test and yield files from partners | 12.6 |
| AWS DataSync | Copies files from site storage; use it or Transfer Family for each source | 12.6 |
| AWS Glue | Keeps the data catalog and schemas, and converts files to tables | 12.3, 12.5, 12.6, 12.7 |
| AWS Lake Formation | Controls data access by customer, product and class | 12.5, 12.6 |
| Amazon Athena | Runs SQL queries on yield, test and lot-history data | 12.5, 12.6, 12.7, 12.8 |
| AWS Quick Sight | Yield, process-control and MES dashboards | 12.5, 12.6, 12.7 |
| Amazon Managed Grafana | Equipment dashboards and digital twin views | 12.6, 12.7, 12.8 |
| **Models and simulation** | | |
| Amazon SageMaker AI | Trains and tracks fault, metrology, yield, vision and lot-forecast models. Includes MLflow, JumpStart, Pipelines and Model Registry. | 12.4, 12.5, 12.7, 12.8, 12.9 |
| AWS Batch | Runs scheduling solvers and what-if simulations | 12.7, 12.8 |
| Amazon EC2 | Hosts a simulator when AWS Batch does not fit | 12.8 |
| **Network, security and operations** | | |
| AWS Direct Connect | Private link from the site to AWS | 12.4 |
| AWS Site-to-Site VPN | Encrypted link, used instead of or as backup to Direct Connect | 12.4 |
| Amazon VPC interface endpoints | Private access to AWS services | 12.4, 12.8 |
| AWS IAM | Permissions for services and connectors | 12.8 |
| AWS IAM Identity Center | Single sign-on for dashboards | 12.8 |
| AWS KMS | Encryption keys for devices and data | 12.4, 12.6 |
| AWS Secrets Manager | Stores equipment-connection credentials | 12.3 |
| AWS Signer | Signs vision models before release | 12.9 |
| Amazon CloudWatch | Monitors gateways and model drift | 12.4, 12.7 |
| AWS Fault Injection Service | Tests how the MES connection handles cloud failures | 12.5 |
| **Only if the stated condition applies** | | |
| Amazon MSK | Replaces EventBridge when MES event volume is too high for it | 12.5 |
| Amazon EKS | Hosts a commercial MES | 12.5 |
| Amazon RDS | Database for a commercial MES | 12.5 |
| Amazon Neptune | Lot-history graph, if Athena genealogy queries become slow | 12.5 |
| AWS Outposts | Runs AWS on-site for applications that cannot wait on the link | 12.4, 12.5 |
| AWS Marketplace | Source of ready-made defect-detection models | 12.9 |

SageMaker Ground Truth is not on the list because it is closed to new customers (section 12.9). SiteWise is listed, but its built-in anomaly detection was not announced for Oregon (section 12.7).

## 13. Cost model for smart manufacturing

This section estimates the cost of the section 12 extension. It is separate from the chip-design costs in section 11, and it belongs in its own AWS account and budget.

### 13.1 Basis and sizing

- Prices are US list prices for us-west-2 from the [AWS public price lists](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/index.json), checked on 28 December 2026 [V]. Volumes are [A]. Costs are [E].
- One month is 730 hours. No free tier, Savings Plan, private discount or tax is included.
- AWS support is added at [10%](https://aws.amazon.com/premiumsupport/pricing/) [V], assuming the manufacturing account shares the Enterprise Support plan already in section 11 [A].

Three sizes match the starting points in section 12.1 and the phases in section 12.11.

| Sizing [A] | Fabless data | Pilot line | Full site |
|---|---:|---:|---:|
| Who it fits | Fabless team, phase 1 | Phases 2 and 3 | Test, assembly or small fab, phase 4 |
| Connected tools | 0 | 5 | 50 |
| Vision stations | 0 | 1 | 4 |
| Edge gateways | 0 | 2 | 10 |
| New test and yield data a month | 200 GB | 200 GB | 1,000 GB |
| MES events a month | 0 | 1 million | 10 million |
| Dashboard users: authors and readers | 2 and 10 | 3 and 20 | 5 and 60 |
| Model training, GPU hours a month | 20 | 100 | 400 |

Data per tool:

- **Full traces:** 400 signals, one reading a second. A published study of one deposition tool reports [more than 400 signals sampled every second](https://pmc.ncbi.nlm.nih.gov/articles/PMC7582566/). At 50 bytes a reading [A], that is 53 GB a month before compression [E]. Traces go through Kinesis Data Streams and Firehose to S3.
- **Summary readings:** 40 key signals, one reading every 10 seconds [A]. Only these go to IoT SiteWise.
- **Images:** 100,000 a month for each vision station at 2 MB each, kept for 3 months [A].
- **Storage:** traces are kept twice, as compressed raw files and as tables, at about 21 GB a month for each tool. Traces, test data and yield data are kept for 12 months [A]. The table below shows month 12, when storage is full.

### 13.2 Monthly AWS cost

| Monthly cost [E] | Fabless data | Pilot line | Full site |
|---|---:|---:|---:|
| SiteWise: summary readings | $0 | $81 | $812 |
| Kinesis and Firehose: full traces | $0 | $73 | $468 |
| S3 storage | $55 | $98 | $621 |
| Transfer Family: partner files | $227 | $227 | $259 |
| Glue and Athena | $69 | $232 | $1,160 |
| SageMaker AI | $63 | $376 | $1,084 |
| MES events and approvals | $0 | $8 | $77 |
| AWS Quick Sight and Managed Grafana | $78 | $200 | $595 |
| TwinMaker and AWS Batch what-if runs | $0 | $0 | $415 |
| Network and Greengrass | $0 | $73 | $513 |
| Other AWS, 20% allowance | $98 | $274 | $1,201 |
| AWS before support | $591 | $1,642 | $7,205 |
| Support, 10% | $59 | $164 | $720 |
| AWS with support | $650 | $1,807 | $7,925 |


Main unit rates [V]: SiteWise [$1.00 per million messages](https://aws.amazon.com/iot-sitewise/pricing/) and $0.50 per million computations; Kinesis on-demand $0.08 per GB in and $0.04 per GB out; Firehose $0.029 per GB, plus $0.018 for format conversion; Glue $0.44 per DPU-hour; Athena $5 per TB scanned; SageMaker AI $1.222 an hour for ml.g6.2xlarge and $0.242 for ml.m7i.xlarge; [TwinMaker $220 a month for up to 1,000 entities](https://aws.amazon.com/iot-twinmaker/pricing/); [Quick Sight $24 per author and $3 per reader](https://aws.amazon.com/quick/quicksight/pricing/); [Greengrass $0.16 per active device a month](https://aws.amazon.com/greengrass/pricing/), confirmed in the us-west-2 price list. [Serverless MLflow has no extra charge](https://aws.amazon.com/about-aws/whats-new/2025/12/sagemaker-ai-serverless-mlflow-ai-development/).

Other quantities, for fabless, pilot and full site [A]: Glue 100, 300 and 1,500 DPU-hours; Athena 5, 20 and 100 TB; SageMaker AI CPU 160, 320 and 1,000 hours, plus 0, 1 and 2 always-on endpoints; what-if runs 200 hours at the full site. The pilot uses two Site-to-Site VPN connections. The full site adds two 1 Gbps Direct Connect ports. The 20% allowance covers logs, keys, private endpoints, IoT Core, requests and data transfer.

What this shows:

- **The AWS bill is modest.** The pilot costs about $1,807 a month and the full site about $7,925 [E]. Integration work and equipment will probably cost more.
- **Most of the full-site bill is not sensor data.** Model training and hosting, data preparation and storage are larger.
- **Each added tool costs about $37 a month** [E], before support, if the data path above is followed.

### 13.3 Cost by use case

| Use case, with allowance and support [E] | Pilot line | Full site | Main driver |
|---|---:|---:|---|
| Industrial protocols and edge data | $204 | $1,690 | Signals per tool and reading rate |
| MES integration | $10 | $102 | Event count |
| Process optimization | $432 | $1,173 | Training and hosting hours |
| Vision-based defect detection | $83 | $331 | GPU training hours and image storage |
| Digital twin and what-if simulation | Not in pilot | $547 | TwinMaker tier and simulation hours |
| Shared costs | $1,078 | $4,082 | Users, data preparation and storage |
| Total | $1,807 | $7,925 | |

The split gives vision 40% of the GPU training hours and gives process optimization the rest of SageMaker AI [A].

Shared costs are the data foundation, network, dashboards, allowance and support. They are needed whichever use case comes first.

### 13.4 One-time costs outside AWS

These are placeholders, not vendor quotes [A]. Replace them before approval.

| Item | Unit cost [A] | Pilot line | Full site |
|---|---:|---:|---:|
| Edge gateway, industrial PC | $3,000 | $6,000 | $30,000 |
| Vision station: camera, optics, lighting, edge GPU | $25,000 | $25,000 | $100,000 |
| SECS/GEM or Interface A adapter, per tool | $5,000 | $25,000 | $250,000 |
| Spares and contingency, 20% | | $11,200 | $76,000 |
| Total [E] | | $67,200 | $456,000 |


Not included: staff, system integration, MES vendor changes, cleanroom installation, network cabling, carrier circuits, safety validation, and any commercial MES or simulator license. Integration is likely to be the largest cost [A]. Get quotes for the adapter and the MES interface first.

### 13.5 Cost through the rollout

| Phase | Weeks [A] | Monthly rate [E] | Phase cost [E] | Running total [E] |
|---|---:|---:|---:|---:|
| 0. Prepare | 5 | $162 | $187 | $187 |
| 1. Data first | 7 | $650 | $1,050 | $1,237 |
| 2. Connect | 10 | $1,807 | $4,169 | $5,406 |
| 3. Advise | 14 | $1,807 | $5,837 | $11,243 |
| 4. Scale | 19.5 | $4,866 | $21,897 | $33,140 |


Phase lengths are the midpoints of the ranges in section 12.11 [A]. Phase 0 is charged at 25% of the fabless cost, phases 2 and 3 at the full pilot cost, and phase 4 at the average of the pilot and full site [A].

### 13.6 What moves the cost

Change in monthly AWS cost from the full-site case, before support.

| Change [A] | Monthly AWS change [E] | Versus full site [E] |
|---|---:|---:|
| Send all 400 signals to SiteWise every second, one message per reading | +$96,509 | +1,339% |
| 500 tools instead of 50, other sizing unchanged | +$16,647 | +231% |
| Traces at 10 readings a second instead of 1 | +$7,873 | +109% |
| Run vision in AWS on 4 GPU servers, always on | +$3,948 | +55% |
| Keep data 36 months instead of 12 | +$1,359 | +19% |
| Triple the training hours | +$1,173 | +16% |


The 10-readings case is realistic for some tools: etch tools can have [several hundred sensors sampled at 5 to 10 Hz](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=961532).

Rules that follow:

1. Send summaries to SiteWise and full traces to S3. This is the most important cost decision in the section. SiteWise [charges by message and by computation](https://aws.amazon.com/iot-sitewise/pricing/).
2. Run vision at the edge. It meets the response target and avoids GPU servers running all month in AWS.
3. Move traces older than 90 days to a colder S3 class once retrieval needs are known.
4. If readings are not needed live, use SiteWise buffered ingestion, which AWS meters at [up to 60 data points per message instead of 10](https://aws.amazon.com/iot-sitewise/pricing/) [V]. Each ingestion period is billed for at least 10 MB or 2,000 messages [V], so send large, infrequent batches. Small batches can cost more than live ingestion.

### 13.7 Budget and value check

- **Keep this budget separate.** The section 11 baseline leaves only $6,016 a month under the $75,000 steady limit [E]. The full site would exceed that room.
- **Suggested limits, including support [A]:** $1,500 a month for the fabless case, $3,500 for the pilot and $10,000 for the full site. Set AWS Budgets alerts at 50%, 80% and 100%.
- **Break-even:** divide the monthly cost by the value of one saved wafer. At $3,000 a wafer [A], the full-site AWS cost equals about 3 saved wafers a month [E]. Add integration and staff costs before using this in a business case.
- **Do not commit early.** Measure one pilot tool for 30 days, then replace the reading rate, image size and training hours above.

Recommendation: a fabless team should fund phase 1 only. A site owner should fund the pilot, then approve the full site only when the section 12.10 metrics are met and the measured cost per tool is known.

## 14. Risks, open questions and confirmations

| # | Topic | Question | Owner | Needed by | Default if unanswered |
|---|---|---|---|---|---|
| 1 | License terms | Is use in AWS allowed, in which Region, for which users and affiliates? | Procurement with each vendor | Before pilot | No migration of that tool |
| 2 | License servers | Which host ID is supported on EC2: ENI MAC address, VM UUID, Elastic IP or machine fingerprint? Are standby servers and three-server license groups supported? What does rehosting cost? | CAD with vendors | Day 30 | Independent split servers |
| 3 | Flexible licensing | What are the per-minute rates, minimums, and tool coverage? | Procurement | Day 45 | Term licenses only |
| 4 | PDK and NDA | Is this AWS design approved by the foundry? Are copies, FlexCache and backups allowed? | Foundry liaison | Before any PDK upload | Front-end stages only, with no PDK |
| 5 | Export control | Which packages are 3D006, 3D007 or 3D008? Is remote access from other countries an export? | Export counsel | Before user onboarding | US persons, US Region, uncontrolled packages |
| 6 | Data residency | Do customer contracts limit Region, support access or backup location? | Legal | Day 30 | Single Region, no cross-Region copies |
| 7 | AI on vendor documents | May manuals, PDK documents and logs be indexed or sent to a model? | Legal, vendors, foundry | Before indexing | Internal documents only |
| 8 | Vendor agents | Where does the model run, and what is retained? | Security | Before trial | Disabled |
| 9 | Tool certification | Which tool versions, OS and CPU types are foundry-certified? | CAD | Day 45 | x86 with certified versions |
| 10 | Capacity | Can AWS reserve X8aedz and X8i for tape-out weeks? | AWS account team | 60 days before tape-out | R8a and R8i as fallback |
| 11 | PCS features | Does `reclaim_licenses` work with remote licenses in PCS? Are 10 queues enough? | Platform team | Pilot | REQUEUE by QOS only |
| 12 | Model availability | Which models run with zero retention in this Region? | AI lead | Before AI pilot | Self-hosted open model |
| 13 | Advanced-chip presumption | Does the finished chip meet the conditions to avoid being presumed controlled? See the note below. | Export counsel | Before the foundry accepts the order | No tape-out release |
| 14 | Tape-out to silicon schedule | What are the quoted mask, fab and assembly dates? Which shuttle dates fit? Can any wafers be held for a metal fix, and at which layer? | Foundry liaison | Before RTL freeze | Late end of the range in section 3.4 |
| 15 | Package and substrate | Which package, which substrate, and what lead time? | Operations, assembly house | End of architecture | Existing or wire-bond package |
| 16 | Fix and qualification budget | Who funds one shuttle respin of the test chip? If it becomes a product, who funds the full mask set and one fix, and which qualification standard applies? | Product lead | Before tape-out | No production commitment; section 11.5 figures as placeholders |
| 17 | RTL drafting tools | Which simulator and lint tools are licensed today? Where does the vendor agent run its model, and what does it keep? Which Bedrock model works with retention `none`? | RTL lead, security | Before the RTL trial | Bedrock only, on non-PDK blocks |
| 18 | Manufacturing data | Who owns tool, test and image data, and may it leave the site? Which MES and equipment host are in use, and which interfaces does each vendor support? | Fab or test-house liaison, legal | Before phase 0 in section 12.11 | Test and yield data only |
| 19 | Manufacturing cost inputs | How many tools, signals and readings a second? How many images a day? What do the adapter, MES and vision suppliers quote? | Fab or test-house liaison, procurement | Before phase 2 in section 12.11 | Section 13 pilot sizing and placeholders |

Note on question 13: for logic at 16/14 nm or below, fabs and packaging houses must presume the chip is controlled unless set conditions are met. One condition uses the [transistor count of the whole package, below 30 billion](https://www.federalregister.gov/documents/2025/01/16/2025-00711/implementation-of-additional-due-diligence-measures-for-advanced-computing-integrated-circuits). The test chip is far below that [E]. A [November 2026 rule narrowed who may use these conditions](https://www.federalregister.gov/documents/2026/11/19/2026-23529/addressing-remote-access-to-advanced-semiconductors), based on where the designer or its parent company is located.

What may change soon:

- The export rule is an interim final rule. [Comments are due by 16 February 2027](https://www.federalregister.gov/documents/2026/12/15/2026-25447/implementation-of-certain-controls-on-critical-quantum-and-semiconductor-technologies).
- Vendor agent availability, Graviton support, X9gdz preview status and Spot data.
- AWS service status. Check the [service lifecycle list](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html) before each phase.
- Slurm versions on PCS have [published end-of-life dates](https://docs.aws.amazon.com/pcs/latest/userguide/slurm-versions.html).

## 15. Summary

This spec describes one AWS platform that takes a chip from specification to working silicon, using Synopsys, Cadence and Siemens EDA tools. It is planned for a 45-engineer fabless team [A]. AI assistance is part of the plan. Smart manufacturing is optional, and 3D-IC design is out of scope.

**The main conclusion:** the design is workable on AWS, but written approvals decide the schedule, and EDA licenses are expected to cost far more than AWS [E]. Get the approvals first, prove the platform on the MAC array, then move whole projects. The payoff comes from using that capacity early, on verification and trial place and route, to lower the chance of a respin.

### 15.1 Conclusions by topic

| Topic | Conclusion | Section |
|---|---|---|
| Starting point | With a data center, use a hybrid and move regressions first. With no data center, build fully in AWS. | 6, 8, 9 |
| Front-loading | Run more simulation before RTL freeze and start trial place and route on early netlists. Keep the nightly set at its current size and spread added tests across the week. Extra compute helps only if it targets coverage gaps. | 8.3, 9, 11.5 |
| Compute | Run Slurm on AWS PCS for new work. Keep LSF where its license policies are already in use. Use Spot only for short, restartable jobs, never for place and route or signoff. | 5, 7.3 |
| Storage | Keep golden data on FSx for ONTAP, scratch on FSx for Lustre and archives in S3. | 7.2, 7.4 |
| Licenses | Put license servers in the same Region as the jobs. Reduce license wait before adding cores. | 7.3, 11.3 |
| Tape-out to silicon | Freeze the design environment until validation is complete, or until production release for a product. Budget for one silicon fix. | 3.4 |
| AI assistance | Start with read-only search and log triage. Add RTL drafting once its checks are automatic. AI never approves its own work. | 10 |
| Smart manufacturing | A fabless team needs test and yield data only. Equipment, MES and digital twin work is for fab or test-floor owners. | 12, 13 |

### 15.2 Key numbers

AWS costs include support. They exclude tax and staff.

| Item | Figure | Section |
|---|---|---|
| AWS for chip design, steady month | $68,984 [E], against a $75,000 budget [A] | 11.4 |
| AWS for chip design, tape-out month | $87,729 [E], against a $125,000 ceiling [A] | 11.4 |
| AWS for chip design, full year | About $1 million, with contingency [A]; about $1.17 million with the front-loading package and contingency [E] | 11.4 |
| EDA licenses | $375,000 a month, placeholder [A]; about 84% of run cost [E] | 11.3 |
| Greenfield build, first stage to steady use | $13,412 to $65,453 a month [E] | 8.6 |
| Smart manufacturing, separate budget | $650 a month for fabless data, $1,807 for a pilot line, $7,925 for a full site [E] | 13.2 |
| Packaged first silicon | About 19 weeks after tape-out [E] | 3.4 |
| Production release, only for a product with its own masks | About week 35 with no fix, or week 53 with one metal fix [E] | 3.4 |
| One shuttle respin of the test chip, direct cost | About $3.3 million to $7.6 million, depending on how long the team stays on it [E] | 11.5 |
| One respin with dedicated masks, direct cost | About $4.0 million for a metal fix or $9.9 million for a full respin, before the cost of delay [E] | 11.5 |

### 15.3 Priorities, in order

1. Get written approval on licenses, PDK use and export control.
2. Build a small, secure platform with Region-local license servers.
3. Run the MAC array and one real regression. Compare results, cost and license wait.
4. Move regressions, then use the added capacity to front-load: raise simulation volume before RTL freeze, and start trial place and route on snapshots of early netlists.
5. Move synthesis and timing, then production physical design on a new project. Never split a live physical database between sites.
6. Launch AI search and log triage during the pilot. Start RTL drafting only when the section 10.4 checks run automatically.
7. Start manufacturing work only when data rights, yield data and shared lot and wafer keys are in place.

### 15.4 Roadmap

This roadmap assumes an existing data center. A greenfield team follows section 8.3 instead of the first two windows.

| Window | Main work | Decision at the end |
|---|---|---|
| Days 0-30 | Send vendor, foundry and counsel questions. Collect 90 days of past job, license and storage data. Set up accounts, network, encryption keys and logging. | Are licenses and PDK cleared for a pilot? If not, continue only with front-end work that uses no PDK. |
| Days 30-90 | Deploy PCS, storage, desktops and license servers. Test failover and restore. Run the finished MAC array and shadow one nightly regression. Pilot AI search and log triage. | Do results match, and do cost and license wait meet targets? Approve wave 1 or roll back, and choose the shuttle run date with the foundry. |
| Days 90+ | Move work in the waves in section 9. Start trial place and route in wave 1, and raise simulation volume before RTL freeze. Add Direct Connect, and buy Savings Plans for stable use. Run the RTL drafting trial and test one vendor AI optimizer. | Is the first cloud tape-out successful? If so, set the on-premises exit date. |

### 15.5 Decision needed now

The steering group should approve the pilot scope and name one owner each for vendor terms, foundry approval and export review. Before committing to the budget, replace the placeholder team size and license spend with actual figures, and decide whether to fund the front-loading package (section 11.5). The open questions are in section 14.

## 16. Appendices

### Appendix A. Glossary

| Term | Meaning |
|---|---|
| ATPG | Automatic test pattern generation |
| CDC / RDC | Clock-domain / reset-domain crossing checks |
| DFT | Design for test |
| DRC / LVS | Design rule check / layout versus schematic |
| ECO | Engineering change order, a late targeted fix |
| ECCN | Export Control Classification Number, the US code that sets license rules for an item |
| EM / IR | Electromigration / voltage drop |
| ENI | Elastic network interface |
| FDC | Fault detection and classification from tool sensor data |
| FlexCache | ONTAP cache of a remote volume |
| GDSII / OASIS | Layout file formats sent to the foundry |
| GLS | Gate-level simulation |
| HLS | High-level synthesis |
| Interface A | SEMI standards for high-rate equipment data, also called Equipment Data Acquisition |
| Line yield | Good wafers finished divided by wafers started |
| MAC | Multiply-accumulate |
| MES | Manufacturing execution system: tracks lots, routes, holds and recipes |
| Metal fix | A silicon repair that changes wiring layers only and reuses the transistor layers |
| NDA | Non-disclosure agreement |
| ODCR | On-Demand Capacity Reservation: holds EC2 capacity, billed while held |
| OEE | Overall equipment effectiveness: availability, speed and quality combined |
| OPC UA | Open industrial protocol for structured machine data |
| OT | Operational technology: the systems that run equipment and plant |
| PCS | AWS Parallel Computing Service, the managed Slurm service |
| PDK | Process design kit from the foundry |
| QoR | Quality of results: timing, power, area |
| QOS | Slurm quality of service: limits and priority |
| R2R | Run-to-run control: adjusts settings between lots or wafers |
| RAG | Retrieval-augmented generation |
| RPO / RTO | Recovery point objective, the most data loss allowed / recovery time objective, the longest outage allowed |
| SDC / UPF | Timing constraint / power intent formats |
| SECS/GEM | SEMI standards for messages and control between a fab host and its tools |
| Shuttle (MPW) | A wafer run shared by several designs to split mask cost |
| SPC | Statistical process control |
| SPEF | Extracted parasitics format |
| STA | Static timing analysis |
| STDF | Standard Test Data Format |
| UVM | Universal Verification Methodology |
| Virtual metrology | Predicting a wafer measurement from tool sensor data |
| WIP | Work in progress: lots started but not finished |
| X-factor | Cycle time divided by raw process time |

### Appendix B. Tool-to-AWS matrix

| Tool group | Partition | First EC2 choice | Fallback | Work storage | Spot | Graviton |
|---|---|---|---|---|---|---|
| VC SpyGlass, Jasper Superlint/CDC, Questa Lint/CDC | `frontend` | M8a | R8a | Lustre | Yes | Test; Jasper reported |
| VCS, Xcelium, Questa One Sim | `regress` | M8a | M8azn, R8a | Local or Lustre | Yes, about 1 hour jobs | VCS and Xcelium reported; test |
| VC Formal, Jasper, Questa One SFV | `formal`; `frontend` for bug hunting | R8a | X8i | Local or Lustre | Bug hunting only | Jasper reported |
| Stratus, Catapult | `impl` | M8azn | R8a | Lustre | No | Confirm |
| Fusion Compiler, Genus, Oasys-RTL | `impl` | M8azn | R8a | Lustre | No | Fusion Compiler reported |
| TestMAX, Modus, Tessent | `impl` | R8a | M8azn | Lustre | No | Confirm |
| Formality, Conformal, FormalPro | `impl` | R8a | X8i | Lustre | No | Confirm |
| Fusion Compiler, Innovus, Aprisa place and route | `pnr` | X8aedz | R8a, X8i | Lustre and local NVMe | No | After signoff correlation |
| StarRC, Quantus, Calibre xACT | `pnr` | R8a | X8aedz | Lustre | No | Confirm |
| PrimeTime, Tempus | `signoff` | R8a | X8i | Lustre | No | PrimeTime reported |
| RedHawk-SC, Voltus, mPower | `signoff` | X8i | R8a | Lustre | No | Confirm |
| Silicon diagnosis: TestMAX Diagnosis, Modus, Tessent Diagnosis | `signoff` | R8a | X8i | ONTAP restricted volume, S3 | No | Confirm |
| IC Validator, Pegasus, Calibre | `pv` | X8aedz | R8a | Lustre | No | IC Validator and Calibre reported |

"Reported" means named on an AWS page: [VCS, PrimeTime, Fusion Compiler, IC Validator and Calibre](https://aws.amazon.com/ec2/instance-types/c9g/), or [Xcelium and Jasper](https://aws.amazon.com/ec2/instance-types/x8g/). It does not confirm your version or foundry certification.

### Appendix C. Sample Slurm partition design

Conceptual only. All limits are assumptions [A]. PCS applies these through its API as custom settings, not through a hand-edited slurm.conf.

| Partition | Node group | Purchase | Max nodes | PriorityTier | Default QOS | Max time | Preemption |
|---|---|---|---|---|---|---|---|
| `interactive` | M8i, R8a | On-Demand | 20 | 80 | `inter` | 12 h | Off |
| `frontend` | M8a, R8a | Spot with On-Demand overflow | 40 | 40 | `normal` | 8 h | Requeue |
| `regress` | M8a; M8azn for the slowest tests; R8a for large elaborations | Spot and On-Demand node groups for M8a; On-Demand for the others | 120 | 20 | `regr` | 4 h | Requeue |
| `formal` | R8a, X8i | On-Demand | 16 | 40 | `normal` | 72 h | Off |
| `impl` | M8azn, R8a | On-Demand | 24 | 60 | `normal` | 48 h | Off |
| `pnr` | X8aedz, R8a | On-Demand, ODCR at peak | 16 | 70 | `pd` | 168 h | Off |
| `signoff` | R8a, X8i | On-Demand, ODCR at peak | 24 | 90 | `signoff` | 96 h | Off |
| `pv` | X8aedz, R8a | On-Demand | 32 | 90 | `signoff` | 72 h | Off |
| `fpga` | F2 | On-Demand | 2 | 40 | `normal` | 24 h | Off |

That is 9 of the 10 default queues [V]. Mixed instance families and Spot/On-Demand pairs need about 21 node groups [E]: 4 each for `frontend` and `regress`, 2 each for the six other mixed queues, and 1 for `fpga`. That is above the default of 10 [V], so request 30 before the pilot. `tapeout` runs on a small, separate cluster in the tape-out account. AI jobs use the `ai-sandbox` QOS inside `frontend` and `regress`.

```text
# Cluster-level intent
SelectTypeParameters     = CR_Core_Memory
AccountingStorageEnforce = associations,limits,qos,safe
PreemptType              = preempt/qos
PreemptMode              = REQUEUE
PreemptParameters        = reclaim_licenses     # validate on PCS
JobRequeue               = 1                    # pnr, signoff jobs use --no-requeue
PriorityWeightQOS        = 10000
PriorityWeightFairshare  = 6000
PriorityWeightAge        = 1500
PriorityWeightJobSize    = 500
PriorityDecayHalfLife    = 7-0

# QOS intent, created in accounting before queues reference it
signoff     priority 1000  preempts regr, ai-sandbox
pd          priority 700   preempts regr, ai-sandbox
inter       priority 600   max 2 jobs per user
normal      priority 400   preempts ai-sandbox
regr        priority 100   MaxTRES per project to protect other work
ai-sandbox  priority 10    20 jobs, no signoff licenses

# License requests are mandatory; example names only
regress: -L sim_a:1       # 4 packed tests run one after another
pnr:     -L pnr_b:1
pv:      -L drc_c:8
```

The baseline packs four tests serially, so each job needs one core and one license for about an hour. If you run them in parallel instead, request four of each.

### Appendix D. Terraform module outline

Structure only. Confirm that the chosen provider covers each PCS and AgentCore resource; use CloudFormation for gaps.

```text
infra/
  envs/            dev/  pilot/  prod/  tapeout/
  modules/
    org-guardrails/     Control Tower controls, service control policies, Region limits, Bedrock retention policy
    network/            VPC, subnets, Transit Gateway, endpoints, DNS, Client VPN
    hybrid/             Direct Connect, VPN, DataSync
    identity/           Identity Center roles, directory, POSIX mapping
    kms/                keys per project and data class
    storage-ontap/      file system, SVMs, volumes, snapshots, FlexCache
    storage-lustre/     file system, metadata IOPS, S3 association
    storage-s3/         archive, exchange, Object Lock, lifecycle
    license-server/     instance pair, persistent ENI, failover, monitoring
    ami-pipeline/       OS image, EDA dependencies, scanner
    pcs-cluster/        controller, accounting, custom settings
    pcs-queues/         launch templates, node groups, queues
    slurm-policy/       accounts, QOS, licenses; runs before pcs-queues
    desktops/           DCV pool, idle stop, session policy
    observability/      dashboards, alarms, cost data exports, budgets
    ai-knowledge/       knowledge bases, vector store, guardrails
    ai-agents/          runtime, gateway, policy, Lambda tools
    tapeout-vault/      restricted account, approvals, export bucket
    smart-fab/          optional: edge gateways, SiteWise, MES events, data lake,
                        twin workspace, vision pipeline
  policies/          policy tests for tags, encryption, public access
```

Keep stateful modules in separate state files from compute. Protect storage, keys and license interfaces from deletion.

### Appendix E. AWS services summary

This appendix lists the AWS services the design uses and what each one does. It adds no new decisions. Details are in the section named in the last column, and modeled costs are in sections 11 and 13.

| Label | Meaning |
|---|---|
| Core | Part of the baseline chip-design platform |
| AI | Needed only for the AI assistant, agents or custom models in section 10 |
| Mfg | Needed only for the smart-manufacturing extension in section 12 |
| Greenfield | Added when there is no existing data center, directory or AWS account structure |
| Alternative | Used only if the stated condition applies |

#### E.1 Compute and scheduling

| Service | Use case in this design | Label | Section |
|---|---|---|---|
| Amazon EC2 | Runs all EDA jobs, desktops and license servers. M8a, M8azn, R8a, X8aedz and X8i cover the main job types. | Core | 5, 7.3 |
| EC2 Spot | Lowers the cost of short, restartable jobs: simulation, lint, CDC and formal bug hunting. Never used for place and route or signoff. | Core | 5 |
| EC2 On-Demand Capacity Reservations | Holds scarce large-memory instances for tape-out months | Core | 11.4 |
| EC2 F2 | FPGA prototype for driver work | Core | 4, 5 |
| EC2 G6 | GPU desktops for layout viewing | Core | 7.5 |
| AWS Parallel Computing Service (PCS) | Managed Slurm: queues, priorities, preemption and job accounting | Core | 7.3 |
| AWS ParallelCluster | Slurm when full configuration control or mixed on-premises nodes are needed | Alternative | 7.3 |
| AWS Batch | Scheduling solvers and factory what-if simulations | Mfg | 12.7, 12.8 |
| AWS Lambda | Checks and submits agent requests to Slurm; runs data rules and connectors | AI, Mfg | 10.1, 12.5 |
| Amazon EKS | Hosts a commercial MES, if that option is chosen | Alternative, Mfg | 12.5 |
| Amazon ECR | Stores versioned edge applications and vision models | Mfg | 12.4, 12.9 |
| AWS Outposts | Runs AWS on-site for factory applications that cannot wait on the link | Alternative, Mfg | 12.4 |

#### E.2 Storage and data movement

| Service | Use case in this design | Label | Section |
|---|---|---|---|
| Amazon FSx for NetApp ONTAP | Golden project data, tools, PDKs and IP. FlexCache connects to the on-premises NetApp system. | Core | 7.4 |
| Amazon FSx for Lustre | Fast scratch space for regressions, place and route, and signoff | Core | 7.4 |
| Amazon S3 | Archive, data exchange, log storage, tape-out releases with Object Lock, and the manufacturing data lake | Core, Mfg | 7.4, 12.6 |
| Amazon EBS | Instance disks and local job temp space where NVMe is not available | Core | 7.4 |
| Amazon EFS | Small shared home directories and automation state | Core | 7.4 |
| Amazon FSx for OpenZFS | Low-latency NFS builds or many small clones, when FlexCache is not needed | Alternative | 7.4 |
| AWS DataSync | First bulk copy from on-premises and scheduled syncs | Core | 5.2, Appendix D |
| AWS Transfer Family | Receives test and yield files from foundry and test-house partners | Mfg | 12.6 |

#### E.3 Network and desktops

| Service | Use case in this design | Label | Section |
|---|---|---|---|
| Amazon VPC | Private subnets and endpoints. Design systems have no public access. | Core | 7.1 |
| AWS Direct Connect | Two dedicated links to the data center for daily hybrid work | Core | 7.1 |
| AWS Site-to-Site VPN | Pilot connection, then backup path | Core | 7.1 |
| AWS Client VPN | Private access for engineers when there is no data center link | Greenfield | 8.1, 8.3 |
| AWS Transit Gateway | Connects the separate AWS accounts and on-premises networks | Core | 7.1 |
| Amazon DCV | Remote desktops, so design data stays in AWS | Core | 7.5 |

#### E.4 Security and governance

| Service | Use case in this design | Label | Section |
|---|---|---|---|
| AWS IAM | Permissions for people, jobs, agents and services | Core | 5.2 |
| AWS IAM Identity Center | Single sign-on with corporate accounts and MFA | Core | 7.1 |
| AWS Organizations | Separate accounts, and policies that limit Regions, services and AI data retention | Core | 7.1, 10.5 |
| AWS Control Tower | Sets up accounts, guardrails and central logs | Greenfield | 8.2, 8.3 |
| AWS Directory Service | Managed Active Directory for Linux users and groups | Greenfield | 8.1, 8.3 |
| AWS KMS | Encryption keys for each project and data class | Core | 7.4 |
| AWS Secrets Manager | Stores service and equipment-connection credentials | Core, Mfg | 5.2, 12.3 |
| AWS CloudTrail | Records account activity in a locked log archive | Core | 7.1 |
| Amazon GuardDuty | Detects suspicious activity | Core | 5.2 |
| AWS Security Hub | Collects security findings in one place | Core | 5.2 |
| Amazon Macie | Finds sensitive data in exchange buckets | Core | 5.2 |
| AWS Signer | Signs edge vision models before release | Mfg | 12.9 |

#### E.5 Monitoring, cost and operations

| Service | Use case in this design | Label | Section |
|---|---|---|---|
| Amazon CloudWatch | Metrics, alarms and logs for storage, licenses, agents and edge gateways | Core | 5.2, 10.1, 12.4 |
| AWS Data Exports | Delivers billing data with the EC2 cost of each Slurm job | Core | 5.2, Appendix D |
| AWS Budgets | Alerts against the steady-month and peak-month limits | Core | 5.2, 11.4 |
| Compute Savings Plans | Lower rates for the stable part of compute, after 60-90 days of real use | Core | 11.4 |
| AWS Enterprise Support | Technical support, included in both monthly limits | Core | 11.3 |
| AWS CloudFormation | Fills gaps where Terraform does not cover a resource | Core | Appendix D |
| Amazon Managed Grafana | Cost and quality dashboards for the EDA platform; equipment dashboards and digital twin views at the factory | Core, Mfg | 7.2, 12.8 |
| AWS Fault Injection Service | Tests how the MES connection handles cloud failures | Mfg | 12.5 |

#### E.6 AI and machine learning

| Service | Use case in this design | Label | Section |
|---|---|---|---|
| Amazon Bedrock | Models for engineering questions, log explanations, and RTL and testbench drafts | AI | 10.2-10.4 |
| Amazon Bedrock Knowledge Bases | Finds answers in specs, approved documents and bug tickets, with citations | AI | 10.2 |
| Amazon Bedrock Guardrails | Blocks sensitive content and checks that answers match their sources | AI | 10.5 |
| Amazon Bedrock AgentCore | Runs the log-triage agent and limits which tools it can call | AI | 10.3 |
| Amazon S3 Vectors | Customer-managed search index, where key or network control must be proven | Alternative, AI | 10.2 |
| Amazon SageMaker AI | Job-memory prediction, test ranking and custom RTL models. Also fault detection, virtual metrology, vision and lot-forecast models. | AI, Mfg | 10.7, 12.5, 12.7, 12.9 |
| AWS Marketplace | Source of ready-made defect-detection models | Alternative, Mfg | 12.9 |

#### E.7 Industrial IoT and digital twin

| Service | Use case in this design | Label | Section |
|---|---|---|---|
| AWS IoT Greengrass V2 | Runs data collection, buffering and vision models at the factory | Mfg | 12.4 |
| AWS IoT SiteWise | Collects OPC UA data at the edge, organizes it by tool and chamber, and stores its history | Mfg | 12.3 |
| AWS IoT Core | Gives each device an identity and routes MQTT messages | Mfg | 12.3, 12.4 |
| AWS IoT Device Management | Tracks and maintains the gateway fleet | Mfg | 12.4 |
| AWS IoT TwinMaker | Links tools, lots, alarms and maintenance records in a digital twin | Mfg | 12.8 |

#### E.8 Integration, streaming and analytics

| Service | Use case in this design | Label | Section |
|---|---|---|---|
| Amazon API Gateway | Controlled entry point between the MES and AWS | Mfg | 12.5 |
| Amazon EventBridge | Routes lot events from the MES | Mfg | 12.5 |
| Amazon MSK | Carries MES events when volume is too high for EventBridge | Alternative, Mfg | 12.5 |
| Amazon SQS | Holds events for retry, and hold requests for the MES | Mfg | 12.5 |
| Amazon SNS | Sends process-control alerts and the daily MES exception list | Mfg | 12.5, 12.7 |
| AWS Step Functions | Runs approval steps before advice reaches the MES | Mfg | 12.5, 12.7 |
| Amazon Kinesis Data Streams | Streams high-rate sensor traces | Mfg | 12.3 |
| Amazon Data Firehose | Delivers sensor streams and MES events to S3 | Mfg | 12.3, 12.5 |
| AWS Glue | Data catalog for EDA metrics; schemas and conversion to tables for factory data | Core, Mfg | 7.2, 12.3, 12.6 |
| AWS Lake Formation | Controls data access by customer, product and class | Mfg | 12.5, 12.6 |
| Amazon Athena | SQL queries on job, coverage and billing data, and on yield, test and lot-history data | Core, Mfg | 7.2, 12.6, 12.7 |
| AWS Quick Sight | Yield, process-control and MES dashboards | Mfg | 12.5, 12.6, 12.7 |
| Amazon RDS | Database for a commercial MES, if that option is chosen | Alternative, Mfg | 12.5 |
| Amazon Neptune | Lot-history graph, only if Athena queries become too slow | Alternative, Mfg | 12.5 |

#### E.9 Services to avoid

| Do not use | Use instead | Section |
|---|---|---|
| Research and Engineering Studio | Amazon DCV on EC2 | 7.5 |
| CloudTrail Lake, [closed to new customers](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html) | CloudTrail logs in S3, searched in CloudWatch | 7.1 |
| Bedrock Agents Classic | Bedrock AgentCore | 10.3 |
| Retired or closed IoT, vision and SageMaker services | The current services listed in Appendix E.5 to E.8 | 12 |

Start with the Core services only. Add the AI and Mfg groups when their own start conditions in section 15.3 are met. Service names and availability were checked in December 2026, so confirm both again before deployment.

### Appendix F. Reference links

- [RES end of support](https://docs.aws.amazon.com/res/latest/ug/res-end-of-support.html)
- [2026 Siemens EDA and Wilson Research verification study](https://blogs.sw.siemens.com/verificationhorizons/2026/09/08/the-2026-functional-verification-study/)
- [Siemens EDA supplemental terms](https://assets.ctfassets.net/17si5cpawjzf/1uji2gUS1mIWqS6QYdwWQL/f454b9b1f6279c5c43fcf22dd82663df/EDA_ST_V1.6_2025.06.18_EN.pdf)
- [BIS interim final rule, Federal Register](https://www.federalregister.gov/documents/2026/12/15/2026-25447/implementation-of-certain-controls-on-critical-quantum-and-semiconductor-technologies)
- [BIS remote access rule, November 2026](https://www.federalregister.gov/documents/2026/11/19/2026-23529/addressing-remote-access-to-advanced-semiconductors)
- [Google TPU performance analysis](https://arxiv.org/pdf/1704.04760)
- [16 nm 128 Mb SRAM, ISSCC 2014](https://ui.adsabs.harvard.edu/abs/2014issc.conf..114C/abstract)
- [Legal 500 summary of the BIS rule](https://www.legal500.com/intelligence/united-states/international-law/bis-imposes-worldwide-license-requirement-on-critical-quantum-and-semiconductor-technologies)
- [Europractice 2027 shuttle schedule and prices](https://europractice-ic.com/schedules-prices-2027/)
- [Synopsys Platform Architect](https://www.synopsys.com/services/design-services/arm-based-solution.html)
- [Synopsys Virtualizer](https://www.synopsys.com/verification/virtual-prototyping/virtualizer.html)
- [Cadence Helium](https://www.cadence.com/en_US/home/cadence-live/2025/americas/repository.html)
- [Siemens Catapult HLS](https://www.siemens.com/lv-lv/products/ic/catapult-high-level-synthesis/)
- [Synopsys Verdi and signoff overview](https://www.synopsys.com/blogs/chip-design/rtl-vs-functional-signoff-differences.html)
- [Cadence Stratus HLS](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/synthesis/stratus-high-level-synthesis.html)
- [Siemens SLEC](https://www.siemens.com/en-gb/products/ic/ic-design/high-level-synthesis-and-verification-platform/)
- [Synopsys VC SpyGlass](https://www.synopsys.com/verification/static-and-formal-verification/vc-spyglass.html)
- [Cadence Jasper Superlint](https://www.cadence.com/en_US/home/tools/system-design-and-verification/formal-and-static-verification/jasper-verification-platform/jaspergold-superlint-app.html)
- [Cadence Jasper CDC/RDC](https://www.cadence.com/en_US/home/tools/system-design-and-verification/formal-and-static-verification/jasper-static-verification-apps.html)
- [Siemens Questa Design Solutions](https://www.siemens.com/en-us/products/ic/questa-one/design-solutions/)
- [Siemens Questa RDC](https://www.siemens.com/en-us/products/ic/questa-one/design-solutions/reset-domain-crossing/)
- [Synopsys low-power verification paper (VC Formal, VCS)](https://www.synopsys.com/content/dam/synopsys/verification/white-papers/verification-e2e-low-power-wp.pdf)
- [Cadence verification tools](https://www.cadence.com/en_US/home/tools/system-design-and-verification.html)
- [Cadence Verisium announcement](https://newsroom.cadence.com/press-releases/press-release-details/2022/Cadence-Revolutionizes-Verification-Productivity-with-the-Verisium-AI-Driven-Verification-Platform-09-13-2022/default.aspx)
- [Siemens Questa One Sim](https://www.siemens.com/en-us/products/ic/questa-one/simulation/questa-one-sim/)
- [Synopsys ZeBu-200 and HAPS-200](https://www.synopsys.com/blogs/chip-design/introducing-zebu-200-haps-200.html)
- [Siemens Veloce CS](https://www.siemens.com/en-us/products/ic/hav/veloce-cs/)
- [Cadence Jasper formal apps](https://www.cadence.com/en_US/home/tools/system-design-and-verification/formal-and-static-verification/jasper-core-formal-apps.html)
- [Synopsys digital design family](https://www.synopsys.com/implementation-and-signoff/fusion-design-platform.html)
- [Cadence Conformal](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/conformal-technologies.html)
- [Siemens FormalPro](https://www.siemens.com/en-us/products/ic/formalpro-equivalence-checking/)
- [Questa One SFV RTL Equivalence](https://www.siemens.com/en-us/products/ic/questa-one/dft-verification/)
- [Synopsys Fusion Compiler](https://www.synopsys.com/implementation-and-signoff/rtl-synthesis-test.html)
- [Cadence IC design flow tools](https://www.cadence.com/en_US/home/explore/what-is-ic-design.html)
- [Siemens IC tool portfolio](https://www.siemens.com/en-us/products/ic/offerings/)
- [Synopsys TestMAX](https://www.synopsys.com/ai.html)
- [Siemens Tessent](https://www.siemens.com/en-us/products/ic/tessent/test/)
- [Synopsys IC design flow tools](https://www.synopsys.com/glossary/what-is-ic-design.html)
- [Calibre xACT lab description](https://www.siemens.com/en-us/events/u2u-conference/north-america/usability-lab/)
- [Cadence Certus datasheet](https://www.cadence.com/en_US/home/resources/datasheets/cadence-certus-closure-solution-ds.html)
- [Synopsys 2025 Form 10-K](https://www.sec.gov/Archives/edgar/data/883241/000088324125000028/snps-20251031.htm)
- [Siemens Calibre physical verification](https://www.siemens.com/en-us/products/ic/calibre-design/physical-verification/)
- [Amazon EC2 F2](https://aws.amazon.com/ec2/instance-types/f2/)
- [Amazon EC2 M8azn launch](https://aws.amazon.com/about-aws/whats-new/2026/02/aws-m8azn-instances-generally-available/)
- [Amazon EC2 X8aedz](https://aws.amazon.com/ec2/instance-types/x8aedz/)
- [EC2 memory-optimized instances](https://aws.amazon.com/ec2/instance-types/memory-optimized/)
- [Amazon EC2 X8i](https://aws.amazon.com/ec2/instance-types/x8i/)
- [Amazon EC2 X9gdz preview](https://aws.amazon.com/about-aws/whats-new/2026/12/high-frequency-graviton5-ec2-x9gdz/)
- [Managed Grafana with Athena](https://docs.aws.amazon.com/grafana/latest/userguide/Athena-adding-AWS-config.html)
- [Managed Grafana with CloudWatch](https://docs.aws.amazon.com/grafana/latest/userguide/adding-CloudWatch-AWS-config.html)
- [Managed Grafana pricing](https://aws.amazon.com/grafana/pricing/)
- [PCS Slurm versions](https://docs.aws.amazon.com/pcs/latest/userguide/slurm-versions.html)
- [PCS quotas](https://docs.aws.amazon.com/pcs/latest/userguide/service-endpoints-quotas.html)
- [PCS cluster Slurm settings](https://docs.aws.amazon.com/pcs/latest/userguide/slurm-custom-settings-cluster.html)
- [AWS EDA Slurm cluster sample](https://github.com/aws-samples/aws-eda-slurm-cluster)
- [IBM LSF 10.1 Fix Pack 16](https://www.ibm.com/docs/en/spectrum-lsf/10.1.0?topic=wn-whats-new-in-lsf-101-fix-pack-16)
- [LSF with EC2 Fleet](https://www.ibm.com/docs/en/spectrum-lsf/10.1.0?topic=connector-using-amazon-ec2-fleet)
- [Amazon Leo PCS case study](https://aws.amazon.com/solutions/case-studies/amazon-leo-pcs/)
- [Slurm FAQ](https://slurm.schedmd.com/faq.html)
- [IBM LSF License Scheduler guide](https://publibfp.dhe.ibm.com/epubs/pdf/c2753081.pdf)
- [PCS pricing](https://aws.amazon.com/pcs/pricing/)
- [NVIDIA acquires SchedMD](https://blogs.nvidia.com/blog/nvidia-acquires-schedmd/)
- [AWS and NetApp EDA storage benchmark](https://aws.amazon.com/blogs/industries/accelerating-eda-with-the-agility-of-aws-and-netapp-data-services/)
- [FSx for OpenZFS performance](https://docs.aws.amazon.com/fsx/latest/OpenZFSGuide/performance.html)
- [Amazon DCV rename](https://aws.amazon.com/blogs/aws/nice-desktop-cloud-visualization-dcv-is-now-amazon-dcv/)
- [Amazon DCV guide](https://docs.aws.amazon.com/dcv/latest/adminguide/what-is-dcv.html)
- [PCS standalone login nodes](https://docs.aws.amazon.com/pcs/latest/userguide/working-with_login-nodes_standalone.html)
- [RES alternatives, AWS HPC Blog](https://aws.amazon.com/blogs/hpc/whats-next-for-research-and-engineering-studio-on-aws/)
- [Synopsys platform roadmap](https://www.synopsys.com/support/licensing-installation-computeplatforms/compute-platforms/compute-platforms-roadmap.html)
- [ESD Alliance OS roadmap](https://www.semi.org/en/communities/esda/OSRoadmap)
- [Astera Labs AWS case study, HPCwire sponsored content](https://www.hpcwire.com/2019/11/11/six-nines-it-astera-labs-case-study-revolutionizing-semiconductor-eda-workflows-with-aws/)
- [Synopsys success story on Astera Labs](https://www.synopsys.com/content/dam/synopsys/cloud/success-story/astera-labs-cloud-success-story.pdf)
- [AWS PCS FAQs](https://aws.amazon.com/pcs/faqs/)
- [Control Tower landing zone setup](https://docs.aws.amazon.com/prescriptive-guidance/latest/designing-control-tower-landing-zone/setup.html)
- [PCS cluster sizes](https://docs.aws.amazon.com/pcs/latest/userguide/working-with_clusters_size.html)
- [AWS Builder Center guide to EDA licensing](https://builder.aws.com/content/3Doi7coovAgolsB3F56I7BiOOpl)
- [EC2 On-Demand quotas](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-on-demand-instances.html)
- [EC2 Spot quotas](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-limits.html)
- [AWS VPC and VPN price list, us-west-2](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonVPC/current/us-west-2/index.json)
- [FSx for ONTAP storage capacity](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/storage-capacity-and-IOPS.html)
- [Bedrock Managed Knowledge Base](https://aws.amazon.com/about-aws/whats-new/2026/06/amazon-bedrock-managed-knowledge-base/)
- [Amazon S3 Vectors](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors.html)
- [Amazon S3 FAQs](https://aws.amazon.com/s3/faqs/)
- [AgentCore Gateway integrations](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-target-integrations.html)
- [AWS services in maintenance](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html)
- [Claude Code with Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/coding-tools-claude-code.html)
- [Claude Code on Bedrock, guardrails](https://code.claude.com/docs/en/amazon-bedrock)
- [Bedrock data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)
- [Synopsys.ai Copilot apps](https://www.synopsys.com/blogs/chip-design/synopsys-ai-copilots-chip-design.html)
- [Cadence ChipStack RTL Generation Agent](https://newsroom.cadence.com/press-releases/press-release-details/2026/Cadence-Expands-ChipStack-AI-Super-Agent-with-a-New-Agent-for-RTL-Generation-and-Early-PPA-Optimization/default.aspx)
- [Questa One Agentic Toolkit](https://news.siemens.com/en-us/questa-one-agentic-ai-toolkit/)
- [Questa One Agentic Toolkit product page](https://www.siemens.com/en-us/products/ic/questa-one/agentic-toolkit/)
- [Nova 2 Lite service card, Bedrock data use](https://docs.aws.amazon.com/ai/responsible-ai/nova-2-lite/overview.html)
- [Bedrock data protection](https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html)
- [AgentCore release notes](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html)
- [Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html)
- [Bedrock contextual grounding](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-contextual-grounding-check.html)
- [Bedrock RAG evaluation metrics](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-evaluation-metrics.html)
- [Bedrock model customization](https://docs.aws.amazon.com/bedrock/latest/userguide/custom-models.html)
- [SageMaker AI model customization](https://docs.aws.amazon.com/sagemaker/latest/dg/customizing-models.html)
- [Bedrock Custom Model Import](https://docs.aws.amazon.com/bedrock/latest/userguide/model-customization-import-model.html)
- [Synopsys AgentEngineer](https://news.synopsys.com/2026-09-28-Synopsys-Powers-Autonomous-Engineering-with-a-Broad-Portfolio-of-Long-Horizon-Agents-and-Autopilot-Platform)
- [Cadence ChipStack](https://www.cadence.com/en_US/home/company/newsroom/press-releases/pr/2026/cadence-unleashes-chipstack-ai-super-agent-pioneering-a-new.html)
- [Siemens Fuse EDA AI Agent announcement](https://news.siemens.com/en-us/siemens-fuse-eda-ai-agent/)
- [Synopsys AI-powered EDA tools (DSO.ai and VSO.ai)](https://www.synopsys.com/blogs/chip-design/synopsys-ai-eda-tools.html)
- [Siemens Questa One announcement](https://news.siemens.com/en-us/siemens-questa-one/)
- [Synopsys SNUG 2024 keynote](https://www.synopsys.com/content/dam/synopsys/snug/snug-2024-synopsys-ceo-sassine-ghazi-keynote.pdf)
- [Fuse EDA AI Agent product page](https://www.siemens.com/en-gb/products/fuse-eda-ai-system/agent/)
- [Cadence Cerebrus](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/soc-implementation-and-floorplanning/cerebrus-intelligent-chip-explorer.html)
- [Cadence Cerebrus AI Studio](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/soc-implementation-and-floorplanning/cadence-cerebrus-ai-studio.html)
- [Cadence InnoStack and ViraStack](https://community.cadence.com/cadence_blogs_8/b/artificial-intelligence/posts/reimagining-chip-design-from-spec-to-signoff-with-cadence-ai-super-agents)
- [Siemens EDA AI, Aprisa AI](https://www.siemens.com/en-us/solutions/electronic-design-automation/eda-ai/)
- [Siemens Calibre Vision AI](https://news.siemens.com/en-us/siemens-eda-ai-dac-2025/)
- [Cadence AgentStack](https://www.cadence.com/en_US/home/company/newsroom/press-releases/pr/2026/cadence-unveils-industrys-first-fully-autonomous-virtual.html)
- [AWS public price list index](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/index.json)
- [EC2 On-Demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/)
- [FSx for ONTAP pricing](https://aws.amazon.com/fsx/netapp-ontap/pricing/)
- [FSx for Lustre pricing](https://aws.amazon.com/fsx/lustre/pricing/)
- [S3 pricing](https://aws.amazon.com/s3/pricing/)
- [Direct Connect pricing](https://aws.amazon.com/directconnect/pricing/pay-as-you-go/)
- [AWS Support plan pricing](https://aws.amazon.com/premiumsupport/pricing/)
- [EC2 Capacity Reservations](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-capacity-reservations.html)
- [Capacity Reservation billing](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/capacity-reservations-pricing-billing.html)
- [UC Davis photomask notes, citing AMD CTO, 2016](https://www.ece.ucdavis.edu/~bbaas/116/notes/Handout.photomasks.pdf)
- [Silicon Analysts wafer and mask price estimates](https://siliconanalysts.com/data/wafer-pricing)
- [NBER working paper 24553 on chip costs](https://www.nber.org/system/files/working_papers/w24553/w24553.pdf)
- [Electronic Design on late-launch cost, 2011](https://www.electronicdesign.com/news/products/article/21793037/missing-your-schedule-can-cost-you-plentyeven-billions)
- [SEMI standards suite overview, December 2025](https://discover.semi.org/rs/320-QBB-055/images/2025-12-10-STANDARDS-SUITE-OVERVIEW-WHITE-PAPER-v14.pdf)
- [TransSECS/IoT SECS/GEM adapter](https://www.secsandgem.com/TransSECSIOT)
- [SECS/GEM and GEM300 standards overview](https://www.secsandgem.com/secs-gem)
- [Greengrass OPC UA collector](https://docs.aws.amazon.com/greengrass/v2/developerguide/iotsitewise-opcua-collector-component.html)
- [AWS IoT SiteWise](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/what-is-sitewise.html)
- [SiteWise Edge destinations](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/gw-destinations.html)
- [Shop Floor Connectivity on GitHub](https://github.com/awslabs/industrial-shopfloor-connect)
- [AWS on semiconductor fab transformation](https://aws.amazon.com/blogs/industries/accelerate-semiconductor-fab-transformation-with-aws/)
- [AWS IoT decision guide](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/iot.html)
- [Greengrass stream manager](https://docs.aws.amazon.com/greengrass/v2/developerguide/manage-data-streams.html)
- [AWS IoT Lens, failure management](https://docs.aws.amazon.com/wellarchitected/latest/iot-lens/failure-management.html)
- [AWS security reference architecture for IoT](https://docs.aws.amazon.com/pdfs/prescriptive-guidance/latest/security-reference-architecture-iot/security-reference-architecture-iot.pdf)
- [Critical Manufacturing MES on AWS](https://docs.aws.amazon.com/solutions/deploying-critical-manufacturing-mes-on-aws/)
- [AWS MES guidance, industrial IoT](https://docs.aws.amazon.com/prescriptive-guidance/latest/mes-on-aws/iiot.html)
- [SEMI on fab cycle time, X-factor, E10 and E79](https://www.semi.org/en/blogs/where-fab-cycle-time-really-goes-scheduling-around-the-bottleneck-tools-in-high-mix-wafer-fabs)
- [FabTime newsletter on wafer fab performance measures](https://www.inficon.com/media/11262/download/FabTimeNewsletter1.06.pdf?v=1)
- [EventBridge event bus targets](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-targets.html)
- [Firehose delivery to Iceberg tables](https://docs.aws.amazon.com/firehose/latest/dev/apache-iceberg-destination.html)
- [AWS MES guidance, data and analytics](https://docs.aws.amazon.com/prescriptive-guidance/latest/mes-on-aws/data-analytics.html)
- [Lake Formation tag-based access](https://docs.aws.amazon.com/lake-formation/latest/dg/tag-based-access-control.html)
- [Iceberg governance on AWS](https://docs.aws.amazon.com/prescriptive-guidance/latest/apache-iceberg-on-aws/governance.html)
- [Virtual metrology for advanced process control, SPIE](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/12955/1295526/Advanced-process-control-by-machine-learning-based-virtual-metrology-for/10.1117/12.3009796)
- [SageMaker Model Monitor availability change](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor-availability-change.html)
- [SiteWise native anomaly detection](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/sitewise-anomaly-detection.html)
- [SiteWise anomaly detection announcement, September 2025](https://aws.amazon.com/about-aws/whats-new/2025/09/aws-iot-sitewise-retraining-anomaly-detection-models/)
- [AWS IoT TwinMaker](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/what-is-twinmaker.html)
- [TwinMaker private endpoints](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/vpc-interface-endpoints.html)
- [SiteWise Monitor availability change](https://docs.aws.amazon.com/iot-sitewise/latest/appguide/iotsitewise-monitor-availability-change.html)
- [AWS on custom defect detection models](https://aws.amazon.com/blogs/machine-learning/train-custom-computer-vision-defect-detection-model-using-amazon-sagemaker/)
- [Wafer bin map classification study](https://pmc.ncbi.nlm.nih.gov/articles/PMC9960339/)
- [Wafer inspection reference architecture](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/electronics-hpc/wafer-inspection-with-machine-learning-architecture.md)
- [AWS Defect Detection Application on GitHub](https://github.com/awslabs/DefectDetectionApplication)
- [SageMaker Ground Truth availability](https://docs.aws.amazon.com/sagemaker/latest/dg/sms.html)
- [Equipment anomaly detection study, Sensors 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC7582566/)
- [AWS IoT SiteWise pricing](https://aws.amazon.com/iot-sitewise/pricing/)
- [AWS IoT TwinMaker pricing](https://aws.amazon.com/iot-twinmaker/pricing/)
- [AWS Quick Sight pricing](https://aws.amazon.com/quick/quicksight/pricing/)
- [AWS IoT Greengrass pricing](https://aws.amazon.com/greengrass/pricing/)
- [Serverless MLflow announcement](https://aws.amazon.com/about-aws/whats-new/2025/12/sagemaker-ai-serverless-mlflow-ai-development/)
- [CIRP paper hosted by NIST](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=961532)
- [BIS advanced computing due diligence rule](https://www.federalregister.gov/documents/2025/01/16/2025-00711/implementation-of-additional-due-diligence-measures-for-advanced-computing-integrated-circuits)
- [Amazon EC2 C9g customer statements](https://aws.amazon.com/ec2/instance-types/c9g/)
- [Amazon EC2 X8g customer statements](https://aws.amazon.com/ec2/instance-types/x8g/)
- [CloudTrail Lake availability change](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html)
