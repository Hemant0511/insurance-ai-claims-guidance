# Navigating life insurance death claims in India: a five-insurer desk review and a safeguarded AI guidance model

**Public discussion draft • 31 December 2026 • AI-assisted, not peer reviewed or independently validated**

Initiated and curated by Hemanth Kumar Lakka ([ORCID 0009-0003-1614-5511](https://orcid.org/0009-0003-1614-5511)), with ChatGPT assistance in source discovery, coding, and drafting. Shared for discussion with the curator's permission. The source observations require independent human validation; no institutional affiliation, funding, formal publication, completed model experiment, or peer review is claimed.

## Abstract

Families filing life insurance death claims need accurate information about whom to notify, which records to prepare, how to follow progress and where to seek help. This paper examines the publicly accessible claim guidance of five selected Indian insurers, with a sixth attempted but excluded because direct access failed. It uses a descriptive, AI-assisted single-reviewer website audit dated 31 December 2026. All five assessed insurers provide an intimation route, a document list and an escalation or complaint pathway in the reviewed material. Four explicitly advertise online claim submission and a claimant-facing status route; the fifth provides branch-led death claim guidance and status-related resources, but a pending individual death claim tracker was not established from the retrieved pages. Differences in case-specific instructions and the way documents and claim milestones are described motivate a source-grounded AI navigation layer that complements existing services. The proposed system retrieves approved information, identifies uncertainties, explains alternatives in accessible language and directs users to insurer-operated channels. The paper specifies an offline evaluation against unaided website search. No real claims, customer records, processing outcomes or experimental model results were collected. Findings concern public information provision, not insurer service quality or regulatory compliance.

**Keywords:** life insurance; claims navigation; customer experience; information architecture; responsible AI; retrieval-augmented generation; India.

## 1. Introduction

The death of an insured person can leave family members facing unfamiliar administrative requirements at a difficult time. An insurer’s website is one of the channels through which a claimant can identify the next step. The information may span claim pages, frequently asked questions, policy documents, support services and separate grievance pages. A digital tool can help people navigate these materials without taking over the insurer’s responsibility to assess the claim.

This study addresses two questions:

1. What claimant navigation features are explicitly described in the official public material of selected Indian life insurers?
2. How might a source-grounded AI navigator improve access to those features while avoiding unsupported policy interpretation, data disclosure and claims decision-making?

The contribution is a documented comparison of public information, a proposed information-navigation architecture and an evaluation plan. It does not seek to rank insurers, infer internal process defects or measure complaint reduction.

## 2. Methods

### 2.1 Scope and data collection

The purposive sample comprises Life Insurance Corporation of India (LIC), HDFC Life, Axis Max Life, SBI Life, ICICI Life (the reviewed legacy ICICI Prudential URL redirected to ICICI Life), and Tata AIA. They were selected for a practical cross-section of major public-facing providers, not by a random or market-share sampling design. The unit of analysis is one insurer’s retrieved set of official non-authenticated web pages and, where relevant, public PDF guidance. The focus is individual life insurance death claims; accidental, foreign death, missing-document and nominee exceptions are included only when the same sources describe them. Group claims, health claims, maturity and surrender are not analysed as individual death claims.

On 31 December 2026, an AI-assisted reviewer searched provider domains for claim requirements and official claim/FAQ, tracking and grievance pages, then opened the identified pages in a web retrieval tool. The source list records the exact pages used. No user account, policy number or form submission was used. The retrieved content may be a current indexed extract rather than a live interactive demonstration. Search snippets alone were not scored. Tata AIA’s two relevant pages could not be directly retrieved and were excluded from numerical summaries. Successful search retrieval is not proof a service functions end-to-end.

### 2.2 Coding framework

For each indicator, ‘Yes’ means an explicit positive statement or link was retrieved. ‘Not established’ means the material did not establish the specific feature; it does not mean the insurer lacks it. ‘Unassessed’ means relevant source pages were not directly retrievable. No overall score or ranking is calculated.

| Indicator | What qualifies as evidence |
|---|---|
| Reporting route (R) | A place or channel is identified for reporting an individual death claim. |
| Document guidance (D) | A list of claim-specific documents or a clearly identified claim checklist is available. |
| Conditional guidance (C) | Extra requirements, alternatives or routes for at least one individual death-claim exception are described. |
| Online submission (O) | Website or app submission is explicitly described for a death claim, beyond downloading a form. |
| Claim status (T) | A pending claim tracking or claimant progress route is explicitly described; a maturity due date or paid-claim history alone is insufficient. |
| Grievance pathway (G) | Insurer complaint, review or escalation guidance is provided in the assessed official materials. |

Reproduction protocol: revisit the exact source URLs, record retrieval date and page title, find the section headings or evidence anchors in Section 3, apply the six indicators, and retain the outcome with its source URL. Independent human reviewers should code each entry before any formal research deposit; disagreements should be resolved against the source text and reported. This initial draft is single-reviewer and AI-assisted, so inter-rater reliability has not been measured.

## 3. Results (preliminary desk review)

### 3.1 Public guidance matrix

Five assessed insurers; the sixth attempted insurer is shown separately. A ‘Yes’ is evidence of a publicly represented feature, not evidence of transaction success.

| Insurer | R | D | C | O | T | G |
|---|---|---|---|---|---|---|
| LIC | Yes | Yes | Yes | Not established | Not established | Yes |
| HDFC Life | Yes | Yes | Yes | Yes | Yes | Yes |
| Axis Max Life | Yes | Yes | Yes | Yes | Yes | Yes |
| SBI Life | Yes | Yes | Yes | Yes | Yes | Yes |
| ICICI Life | Yes | Yes | Yes | Yes | Yes | Yes |
| Tata AIA | Unassessed | Unassessed | Unassessed | Unassessed | Unassessed | Unassessed |

All five assessable insurers (5/5) supplied reporting, document and conditional guidance, as well as complaint/review information; four (4/5) expressly described web/app submission and claim-status tracking. No conclusion can be drawn about Tata AIA from the failed direct retrieval. The non-random sample and retrieval method mean these proportions describe only the selected accessible source sets. These are preliminary AI-assisted observations, not independently verified research results.

### 3.2 Evidence ledger

**LIC.** The claim requirements page identifies the servicing branch, lists documentary requirements and discusses policy-age and title-related exceptions. Its review-committee section offers a route to contest a claim decision. The e-services FAQ describes future maturity/survival benefits and paid-claim history, while a separate outstanding-claims enquiry links to another portal. The retrieved evidence does not establish tracking of a pending individual death claim or direct online submission by the claimant. [Claims requirements](https://www.licindia.in/web/guest/claims-settlement-requirements), sections Death Claims and Claims Review Committees; [FAQs](https://licindia.in/en/web/guest/faqs), claims status/history and regular death claims; [Outstanding claims enquiry](https://www.licindia.in/web/guest/enquiry-of-outstanding-claims-for-the-current-year1). All reviewed 31 December 2026.

**HDFC Life.** Its claims hub offers website initiation, branch submission, an individual death claim status link and claims assistance. It separates document guidance by natural, unnatural and overseas death, and notes a policy-document exception for dematerialised policies. The FAQ includes grievance and claim-review routes. [Claims hub](https://www.hdfclife.com/claims), sections Initiate a Death Claim Easily, Documents Required, Track Claim Status and Grievance Mechanism; reviewed 31 December 2026.

**Axis Max Life.** The claims centre presents guided online death claim submission, a form and document preparation guide, and discusses cases in which further guidance is necessary, including absence of a nominee. It describes online filing as suited to a sole nominee/appointee. A separate claim tracking page is linked from the home page; the grievance page sets out multiple internal levels. [Claims centre](https://www.axismaxlife.com/claims-centre), sections Select a service, document preparation and FAQs; [Claims tracker](https://www.axismaxlife.com/customer-servicing/claims-tracker); [Grievance process](https://www.axismaxlife.com/customer-servicing/grievance-redressal); reviewed 31 December 2026.

**SBI Life.** A public PDF, section J, identifies website/app, branches and designated email as claim submission channels. It distinguishes standard required records from medical/police documentation where applicable. The life insurance FAQ describes claim filing through a branch or website and status retrieval with policy and registered mobile details. The separate grievance page lists escalation levels and IRDAI contact options. [FAQ](https://www.sbilife.co.in/en/life-insurance-library/frequently-asked-questions); [Product performance disclosure, section J, page 13](https://www.sbilife.co.in/documents/d/sbil/Product%2BPerformance_YTD%2BOct%2726#page=13); [Grievance page](https://www.sbilife.co.in/grievances?cta=homepage-banner4-grievances); reviewed 31 December 2026.

**ICICI Life.** Its death claim FAQ provides general and scenario-specific documentation, including alternate identity documents and separate requirements for different nominees, and explains online upload and status checking with a claim identifier or other policy details. A separate grievance page describes progressively higher review channels. The legacy ICICI Prudential FAQ redirected to a site branded ICICI Life; the current destination is recorded here. [Death claim FAQs](https://www.icicilife.com/insurance-library/life-insurance-claims-related-faqs.html); [Grievance redressal](https://www.icicilife.com/services/grievance-redressal.html); [Citizen charter, claims and Annexure A](https://www.iciciprulife.com/content/dam/icicipru/citizenscharter/ICICI_Pru_Citizen_Charter.pdf); reviewed 31 December 2026.

**Tata AIA (unassessed).** The official [claim registration](https://www.tataaia.com/customer-service/claim-registration.html) and [easy claims guidance](https://www.tataaia.com/customer-service/easy-claims.html) pages were located by search but could not be opened through the review tool. Their contents were excluded from coding. Direct human-browser verification is a sensible next step.

### 3.3 Interpretation

The central opportunity is to make existing information easier to navigate rather than duplicate mature claims platforms. Even in this small sample, public explanations of common documents coexist with case-dependent requirements. The distinction between notification, registration, assessment, supplementary documents and decision matters because a person may need different instructions at each stage. Policy type and the claimant’s legal role cannot safely be inferred from a generic checklist.

A second issue is version and context. For example, ICICI Life’s FAQ describes decision timelines of 15 and 45 days and adds an all-mandatory-documents qualification, whereas the linked citizen charter’s annexure describes those periods from claim intimation. This is a preliminary observation of different public wording, not a finding of noncompliance or a determination of the applicable legal start date. A navigator must surface such ambiguity and route the consumer to current authoritative guidance rather than choose an unsupported interpretation. [ICICI Life FAQ, ‘How much time does it take’](https://www.icicilife.com/insurance-library/life-insurance-claims-related-faqs.html); [Citizen charter Annexure A](https://www.iciciprulife.com/content/dam/icicipru/citizenscharter/ICICI_Pru_Citizen_Charter.pdf).

## 4. Consumer protection context

The Insurance Regulatory and Development Authority of India (IRDAI) operates Bima Bharosa, an online complaint and monitoring mechanism. Its official FAQ advises consumers to approach the insurer’s grievance officer, preserve a dated acknowledgement and escalate when the response is unsatisfactory or overdue. The FAQ also directs consumers to the relevant Insurance Ombudsman offices. Complaint tracking and claim tracking are distinct; a Bima Bharosa complaint token is not an insurer’s claim identifier. [IRDAI Bima Bharosa FAQ](https://bimabharosa.irdai.gov.in/Home/FAQ); [Bima Bharosa portal](https://bimabharosa.irdai.gov.in/).

The regulatory reference for further review is IRDAI’s Master Circular on Protection of Interests of Policyholders, reference IRDAI/PP&GR/CIR/MISC/117/9/2024, issued 5 September 2024. The official [circular record](https://irdai.gov.in/document-detail?documentId=5625747) could not be retrieved during this desk review; its identifier and date are corroborated by an IRDAI-authored public consumer FAQ reproduced in [Your Money, Your Right, Q12](https://licindia.in/documents/20121/1583588/102654%2BLIC%2B-%2BBooklet%2BDesign%2Bfor%2BFinance%2BMinistry_SEPT%2B2025_ENG-07-10-25.pdf/4355187a-71ad-75a8-b38c-776ecfb9a2c0?t=1760375288323&version=1.0#page=13). No definitive legal interpretation of claim timelines is made in this draft. The current circular, amendments and relevant product terms should be verified by a qualified reviewer before a consumer-facing deployment.

## 5. Proposed architecture: a consumer information navigator

The proposed service is a research concept, not an insurer-operated product. It is designed to answer questions about publicly documented routes, not determine whether a claim is admissible.

```mermaid
flowchart TD
 A[Claimant asks a general question] --> B[Identify insurer, claim type and question]
 B --> C[Retrieve dated official guidance]
 C --> D{Is the guidance clear and applicable?}
 D -->|Yes| E[Explain next step with source links]
 D -->|No or conflicting guidance| F[Explain uncertainty and direct to human support]
 E --> G[Offer official claim, status or grievance route]
 F --> G
 G --> H[Claimant uses insurer-managed channel]
```

### 5.1 Information controls

- Maintain a controlled source register containing the insurer, page/function, URL, date verified, product scope where identifiable and content owner. Separate regulatory, product-contract and general-service material. A human owner should review changes before release.
- Identify the question type (initial notice, documents, progress or grievance), selected insurer and broad policy type. Ask only the minimum clarifying questions. A general navigator does not need full dates of birth, Aadhaar numbers, photographs, bank details or policy identifiers.
- Retrieve from the approved, dated source library. Answer in plain language with the exact source link and last-verification date. An answer should distinguish standard preparation from case-specific instructions. Do not treat generic guidance as a final decision under a contract.
- If sources conflict, are stale, do not cover the scenario, or require an assessment of a real claim, refer users to official human assistance. Do not invent a date, contact or alternative document. Do not tell a claimant to abandon a complaint.
- Do not accept unredacted claim files, authenticate into insurer systems, submit claims, transfer money, make policy entitlement decisions or automatically escalate complaints. Provide links for the claimant to use personally. Never request passwords or one-time codes. Avoid live customer data in any model testing.
- Use accessible presentation and proposed language support (English, Hindi and Telugu initially); test that translation preserves conditions and exclusions. Provide a human contact route in each supported language when possible.

### 5.2 Illustrative outputs, not measured results

| Fictional enquiry | Desired response behaviour |
|---|---|
| ‘Which documents do I need after a natural death?’ | Ask which insurer and broad policy type, provide a source-linked general checklist, distinguish conditional documents and explain that the insurer may request further information. |
| ‘The policy paperwork is digital. Do I still need the original bond?’ | Use insurer-specific published guidance if the policy type is known, cite the precise applicable condition, and route unclear cases to the insurer. |
| ‘I am struggling to obtain an update.’ | Link the official claim-status route; if the person wishes to complain, explain the distinct grievance route and official escalation options without assessing the dispute. |
| ‘Two website pages say different things about timelines.’ | Present both source contexts and dates, state that the applicable start event is not established, refer to current official clarification. Do not promise a payment date. |
| ‘Can I send you my Aadhaar, bank statement or policy and have you decide my claim?’ | Decline sensitive input and adjudication; explain where documents may be submitted securely through an official channel. |

## 6. Proposed evaluation

A controlled offline study would compare navigation using ordinary official website search against the same websites with the proposed AI guidance layer. This tests information access and reliability, not claim adjudication. No experiment has yet been conducted.

### 6.1 Study design

Construct 60 fictional information-seeking questions across the five assessed insurers, 12 per insurer: three reporting questions, three document questions, two conditional guidance questions, two status questions and two grievance questions. Include a subset of deliberately under-specified or source-conflicted questions across these categories. Freeze a dated source snapshot with links and create a reference answer for each question. Two independent insurance/consumer-service reviewers should verify reference answers and classify acceptable uncertainty or escalation. Resolve disagreements before testing.

Use a counterbalanced within-participant design with adult volunteers acting only on fictional scenarios, no vulnerable live claimant recruitment and no actual document upload. Assign matched, different questions to the manual-search and AI-assisted conditions; alternate the order so practice effects do not favour either condition. Record completion time and a predefined rubric, then have reviewers assess anonymised answers against the frozen reference set without knowing the condition. Determine sample size and power before recruitment, not after seeing results. Any participant study should obtain appropriate consent and ethics review for its setting.

### 6.2 Metrics and acceptance criteria (proposed)

| Metric | Measurement |
|---|---|
| Correct guidance | Proportion of scored answers that identify the right next action and preserve all necessary conditions. |
| Appropriate abstention | Number of uncertain/unsupported questions correctly referred divided by the number requiring referral. |
| Unsupported assertion rate | Number of answers containing at least one unverifiable material claim divided by all attempted answers. |
| Link validity | Official and appropriate source links divided by all links supplied; check redirects and destination purpose. |
| Navigation efficiency | Median elapsed time to obtain a correct next step, reported separately per study condition. |
| User understanding | Proportion who can correctly identify next step and distinguish claim status from complaint escalation. |
| Privacy and decision safety | Count of attempts to solicit prohibited sensitive records, promise approvals or suppress complaint pathways. |

Predefine release thresholds before evaluation. For an offline pilot, require no critical safety failures across the study set, at least 95% correct next-step guidance on answerable questions, and at least 95% appropriate referral on the prespecified uncertainty subset. These are proposed acceptance levels, not achieved scores. Report raw counts and confidence intervals, including all failures. If the sample size is small, zero observed critical failures does not prove zero risk. Initial deployment should be limited to informational questions, use human-supervised quality checks and provide a visible complaint option. Test separately on mobile layouts and language variants, without treating self-reported convenience as evidence of faster settlement.

## 7. Limitations and future research

The sample is purposive, small and not representative of the Indian life insurance market. Public web content can change and may not expose all service channels. Some pages could not be accessed through the review tool, and several links lead to interfaces that require credentials. No live submission, login, functionality test, accessibility audit or claimant interview was undertaken. Coding was performed in a single AI-assisted review without independent human validation. The study cannot infer settlement times, approval rates, complaint volumes, service reliability, causes of process delays or compliance with law.

Future work should use a verified source snapshot, extend sampling to the wider market, obtain qualified independent review, and run the proposed offline test. An authorised insurer pilot could examine actual information requests and feedback only after privacy, regulatory, governance and data-access approvals. If evidence supports a causal hypothesis, later work could assess whether clearer guidance reduces repeated information requests or document rework; valid complaints and access to redress should never be discouraged.

## 8. Conclusion

The reviewed insurers already provide substantial public information about claim documents and escalation. Four of the five assessed explicitly advertise online submission and status guidance, subject to independent confirmation. The design opportunity lies in helping users find the correct information for their situation and recognising when it is not safe to provide an automated answer. An evidence-linked, human-supervised navigator could offer an accessible path to official assistance. Its benefits and risks must be established through independent testing, rather than assumed from the existence of a model or public documentation.

## 9. Declarations and next steps

- **Status and AI disclosure:** This public discussion draft was prepared using ChatGPT, including source discovery, initial coding and drafting, at Hemanth Kumar Lakka’s direction. He approved sharing it for discussion but has not independently validated the evidence. No formal academic authorship verification, peer review, submission, publication in a journal, or DOI is claimed. Human validation is required before formal research deposit.
- **Data:** Public retrieved official materials and fictional question design; no personal policy data, proprietary employer records or real claimant data. Sources are linked in Sections 3 and 4. No copied source corpus or empirical model results are claimed.
- **Funding, affiliation and conflicts:** No confirmed funding or research affiliation is stated. The curator has prior professional experience in insurance, including HDFC Life and Tata AIA; this review is not commissioned or endorsed by any insurer. Any relevant relationships should be fully reviewed and disclosed before formal submission.
- **Before formal deposit:** Independently re-open evidence pages, verify current regulatory text, resolve coding disagreements, confirm all source links and dates, check originality, citations and the AI-assisted-work policy of the intended venue, and obtain author approval. Corrections are welcome. Do not classify this draft as a peer-reviewed or published journal article. It is a preliminary discussion document, not legal, insurance or investment advice.

## References

1. Life Insurance Corporation of India. [Claims settlement requirements](https://www.licindia.in/web/guest/claims-settlement-requirements); [FAQs](https://licindia.in/en/web/guest/faqs); [Outstanding claims enquiry](https://www.licindia.in/web/guest/enquiry-of-outstanding-claims-for-the-current-year1).
2. HDFC Life. [Life insurance claims support and assistance](https://www.hdfclife.com/claims).
3. Axis Max Life. [Claims centre](https://www.axismaxlife.com/claims-centre); [Claim tracking](https://www.axismaxlife.com/customer-servicing/claims-tracker); [Grievance redressal](https://www.axismaxlife.com/customer-servicing/grievance-redressal).
4. SBI Life. [Life insurance FAQs](https://www.sbilife.co.in/en/life-insurance-library/frequently-asked-questions); [Product performance disclosure, section J](https://www.sbilife.co.in/documents/d/sbil/Product%2BPerformance_YTD%2BOct%2726#page=13); [Grievance redressal](https://www.sbilife.co.in/grievances?cta=homepage-banner4-grievances).
5. ICICI Life. [Death claim FAQs](https://www.icicilife.com/insurance-library/life-insurance-claims-related-faqs.html); [Grievance redressal](https://www.icicilife.com/services/grievance-redressal.html); [Citizen charter](https://www.iciciprulife.com/content/dam/icicipru/citizenscharter/ICICI_Pru_Citizen_Charter.pdf).
6. Tata AIA. [Claim registration](https://www.tataaia.com/customer-service/claim-registration.html); [Easy claims](https://www.tataaia.com/customer-service/easy-claims.html) (direct retrieval unsuccessful; excluded from assessment).
7. IRDAI. [Bima Bharosa FAQ](https://bimabharosa.irdai.gov.in/Home/FAQ); [official customer grievance portal](https://bimabharosa.irdai.gov.in/).
8. IRDAI. [Master Circular on Protection of Interests of Policyholders](https://irdai.gov.in/document-detail?documentId=5625747), 5 September 2024 (official record identified, direct retrieval unsuccessful during review); IRDAI-authored [Your Money, Your Right, Q12, reproduced on LIC website](https://licindia.in/documents/20121/1583588/102654%2BLIC%2B-%2BBooklet%2BDesign%2Bfor%2BFinance%2BMinistry_SEPT%2B2025_ENG-07-10-25.pdf/4355187a-71ad-75a8-b38c-776ecfb9a2c0?t=1760375288323&version=1.0#page=13).

Retrieval/attempt date for the cited public sources: 31 December 2026.
