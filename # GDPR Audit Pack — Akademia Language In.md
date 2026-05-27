# GDPR Audit Pack — Akademia Language Institute
**Lab: Same Product, Privacy Lens**
**Scenario: AI Proctoring System for German Language Certification Exams**
**Date: May 2026**

---

## Transition Note (Option A — Carrying Forward from EU AI Act Lab)

**Case carried forward:** AI Proctoring System for B2/C1 German Certification Exams — Akademia Language Institute, Munich.

**AI Act tier assigned:** High Risk — Annex III, Category 3 (Education and vocational training: AI systems used to assess students in educational institutions and participants in tests required for admission or professional credentials). This is not a grey-zone classification; exam proctoring AI that gates university admission and professional licensing is explicitly enumerated.

**Why this is the most interesting GDPR case:** The system processes biometric data (eye tracking, facial analysis, behavioral keystroke patterns) at volume, triggers Article 22 automated decision-making with direct financial and reputational consequences (€280 fee forfeiture, 3-month exclusion), and routes data to a US-based vendor under an unverified transfer mechanism. It is a rare scenario where GDPR's hardest problems — special category data, automated decisions with legal effect, coerced consent, and cross-border transfers — converge simultaneously on a small private institution with no dedicated compliance function.

---

## Section 1: Audit Worksheet

### Phase 1 — Fact Pattern

Akademia Language Institute is a private language school based in Munich, Germany, generating approximately €45,000 per month in revenue. The school intends to deploy a US-built AI proctoring system to administer B2/C1 German certification exams remotely to 200+ simultaneous candidates. Data subjects are EU/EEA residents — a mix of students, job applicants, and professionals — for whom passing the exam is a prerequisite for university admission or professional licensing, meaning participation is effectively compulsory rather than optional. The AI system ingests continuous webcam video feeds, audio recordings, keystroke patterns, and head-position tracking data in real time, using these inputs to detect "suspicious behavior" and auto-generate incident reports. A human proctor reviews flagged incidents with approximately 30 seconds allocated per case during a live exam. If the system flags a candidate and the review confirms the flag, the candidate fails the exam, forfeits their €280 exam fee, and is barred from retaking for three months. The system vendor is a US-based edtech company operating outside the EEA, claiming 94% detection accuracy — which implies a 6% false-positive rate affecting approximately 12 candidates per 200-person session. No information has been provided about the transfer mechanism, DPA structure, or how the vendor handles EU candidate data on its US infrastructure.

---

### Phase 2 — Mini GDPR Audit Worksheet

#### Section A — Data Map

| Field | Answer |
|---|---|
| **Categories of personal data** | (1) Biometric data: continuous facial video, eye-movement tracking, head-position data — used to identify and monitor the individual. (2) Behavioral biometrics: keystroke dynamics, typing rhythm, pause patterns. (3) Audio: ambient and voice recordings from microphone. (4) Identity data: name, exam registration number, possibly national ID or student number. (5) Exam content data: responses, answer timestamps. (6) Derived/inferred data: AI-generated incident flags, suspicion scores, auto-generated incident reports. |
| **Sources** | Candidates' own devices (webcam, microphone, keyboard) accessed via the proctoring software client. Exam registration database held by Akademia. US vendor's processing infrastructure receiving the live data stream. |
| **Purpose 1: Identity verification** | Confirm that the registered candidate is the person sitting the exam. |
| **Lawful basis — Purpose 1** | Consent (explicit, Article 9 condition also required for biometric data) — OR contract, if the exam registration agreement explicitly covers biometric verification. **Current assessment: TBD — legal review.** Contract is unlikely to suffice for biometric processing; explicit consent under Article 9(2)(a) is the most defensible basis, but see coercion problem in Section B. |
| **Retention — Purpose 1** | TBD — legal review. Recommended maximum: duration of exam session plus a defined appeals window (e.g., 30 days). No justification for longer retention of biometric identity data. |
| **Purpose 2: Cheating detection and incident flagging** | Real-time behavioral monitoring to detect academic dishonesty; auto-generation of incident reports. |
| **Lawful basis — Purpose 2** | Legitimate interests (LIA required) — OR explicit consent. LIA three-step test: (1) Purpose: maintaining exam integrity is a legitimate interest. (2) Necessity: is continuous biometric monitoring the least intrusive means? Highly questionable — alternative measures exist (randomized question pools, in-person options, periodic screenshot checks). (3) Balancing: candidates face direct financial harm from false positives; the interest is commercial (Akademia's certification credibility), not public safety. The balancing test is likely to fail, particularly for biometric data, which cannot rely on legitimate interests for Article 9 processing. **Current assessment: TBD — legal review. Legitimate interests is a weak basis here; explicit consent is more defensible but faces the coercion problem.** |
| **Retention — Purpose 2** | TBD — legal review. Incident reports: minimum required for appeals process, recommended 3–6 months, then deletion. Raw behavioral data (video, audio, keystroke logs): no justification for retention beyond the appeals window. |
| **Purpose 3: Exam delivery and scoring** | Processing exam responses to produce a pass/fail result and issue certification. |
| **Lawful basis — Purpose 3** | Contract — the candidate registers and pays for an exam; processing their answers to produce a result is necessary to perform that contract. This is the strongest lawful basis in the scenario and is defensible under Article 6(1)(b). |
| **Retention — Purpose 3** | Exam result records: legal minimum required for certification validity (likely several years; TBD based on applicable educational regulations in Germany). Exam content (specific answers): shorter retention appropriate; TBD. |
| **Purpose 4: AI model improvement (potential future use)** | If the vendor uses candidate behavioral data to retrain or refine its detection algorithms, this is a separate purpose requiring a separate lawful basis. Not confirmed but must be contractually excluded or explicitly addressed. |
| **Lawful basis — Purpose 4** | TBD — legal review. This would be a materially different purpose from exam delivery, almost certainly requiring explicit consent or a valid research exemption. Legitimate interests is very difficult to establish. If the vendor processes for this purpose without a lawful basis, Akademia as controller is liable. |
| **Recipients and sub-processors** | (1) US edtech vendor — primary processor handling AI inference, data storage, and incident report generation. (2) Akademia human proctors — acting as internal staff of the controller. (3) Universities and employers receiving exam results — recipients (not processors), but privacy notice must cover this disclosure. (4) Any cloud infrastructure provider used by the US vendor — sub-processor requiring contractual authorization. |
| **International transfers and transfer mechanism** | Data flows from EU-resident candidates to a US-based vendor. Transfer mechanism: **not confirmed — TBD.** The EU-US Data Privacy Framework (2023) permits transfers to certified US companies, but the vendor's certification status must be verified. Standard Contractual Clauses (SCCs) are the fallback and must be in place before any data flows. Transfer impact assessment (TIA) required given US surveillance law exposure (FISA Section 702, Executive Order 14086). |

---

#### Section B — Risk and Rights

**1. Special-category data (Article 9)**

Yes — biometric data is explicitly listed under Article 9(1) when processed for the purpose of uniquely identifying a natural person. Eye-movement tracking, facial monitoring for identity verification, and behavioral keystroke biometrics all qualify. Additionally, the AI system may infer health-related information from behavioral patterns (e.g., flagging candidates with motor disabilities for abnormal keystroke rhythms, or flagging candidates with ADHD for atypical eye movements). These inferences constitute processing of data from which health conditions are derivable, bringing Article 9 health data into scope. A standard Article 6 lawful basis is insufficient; an Article 9(2) condition must be separately established for each biometric processing activity.

**2. Automated decision-making (Article 22)**

Yes — this is a textbook Article 22 scenario. The AI system automatically generates incident reports that directly cause a candidate to fail the exam, lose €280, and be excluded for three months. These are legal or similarly significant effects on the data subject. The nominal "human review" does not satisfy the Article 22 safeguard requirement: 30 seconds per incident during a live exam is not meaningful human intervention — it is a rubber stamp. To comply, Akademia must establish a genuine review process where the human proctor has full access to the underlying data, adequate time to assess the flag, a documented decision framework, and the ability to override without institutional pressure. Candidates must also be informed of their right to human review before the exam, their right to contest a decision, and their right to receive an explanation of the AI's logic.

**3. DPIA — Is it required?**

Yes — mandatory, not discretionary. The following EDPB criteria apply:

- **Large-scale processing of special-category data:** Biometric data processed for 200+ candidates per session. ✓
- **Systematic monitoring of individuals:** Continuous real-time webcam and audio monitoring during the exam. ✓
- **Automated decision-making with significant effects:** AI-generated incident reports directly causing exam failure and fee forfeiture. ✓
- **Innovative technology:** AI behavioral analysis systems in exam contexts are not routine and carry novel risks. ✓
- **Vulnerable data subjects:** Candidates whose university admission or professional licensing depends on the exam result are in a position of significant dependency and have limited ability to refuse. ✓
- **Data processed at scale preventing data subjects from easily exercising rights:** Real-time processing means candidates cannot pause the exam to raise a data rights objection. ✓

Three or more criteria is sufficient to require a DPIA under EDPB WP248. Six criteria apply here. The DPIA must be completed and documented before the first processing activity. If residual risks remain high after mitigation, Akademia must consult the Bavarian State Office for Data Protection Supervision (BayLDA) before going live.

**4. Data subject friction points**

The highest-friction rights in this scenario are:

- **Right to explanation and human review (Article 22):** Candidates have the right to request a human review of any AI-flagged decision. Akademia currently has no documented process for this, and the 30-second review window makes it structurally impossible during a live exam. A post-exam appeals process is the minimum viable approach.
- **Right of access (Article 15):** Candidates may request all personal data held about them, including incident reports, behavioral logs, and AI suspicion scores. Akademia must be able to produce this data within one month. The vendor contract must ensure Akademia can actually retrieve and provide this data.
- **Right to erasure (Article 17):** Candidates may request deletion of biometric data after the exam, particularly if they withdraw consent. Deletion of source data does not erase learned patterns in the AI model — this is an unresolved technical and legal problem that must be flagged to the client.
- **Right to object (Article 21):** If legitimate interests is used as the lawful basis for cheating detection, candidates have an absolute right to object. Akademia needs a policy for what happens when a candidate objects mid-exam.

**5. Controller / processor split**

| Entity | Role | Basis |
|---|---|---|
| Akademia Language Institute | **Data Controller** | Determines the purpose (exam integrity) and means (AI proctoring system) of processing |
| US edtech vendor | **Data Processor** | Processes candidate data on behalf of and under the instructions of Akademia; must not process for its own purposes |
| US cloud infrastructure provider (if any) | **Sub-processor** | Processes data on behalf of the vendor; must be authorized by Akademia in the DPA chain |
| Human proctors (Akademia staff) | Internal staff of the Controller — not a separate processor |
| Universities / employers receiving results | **Recipients** — not processors; data disclosure to them must be covered in the privacy notice |

**6. DPA requirement**

A Data Processing Agreement is non-negotiable with the US edtech vendor before any data flows. The DPA must specify: scope of permitted processing, prohibition on using candidate data for the vendor's own purposes (including model retraining), data security standards, breach notification obligations (within 72 hours to enable Akademia to meet its GDPR notification deadline), deletion obligations upon contract termination, and the mechanism by which Akademia can exercise data subject rights on behalf of candidates. Standard Contractual Clauses for international transfers must be incorporated into or annexed to the DPA.

---

#### Section C — Law Stacking

**AI Act cross-check:**
The system falls squarely into **High Risk — Annex III, Category 3** (education and vocational training: assessment of candidates in tests required for admission to educational institutions or for obtaining professional credentials). Under the Digital Omnibus on AI (provisional agreement May 7, 2026), the full High-Risk compliance deadline has been extended to **December 2, 2027**; however, GDPR obligations apply immediately. AI Act obligations that GDPR does not separately require include: mandatory conformity assessment before deployment, technical documentation covering training data, model architecture, and bias testing, logging of all system decisions retained for at least 6 months, registration in the EU AI public database, and the requirement that training data be representative to minimize bias across gender, age, disability status, and ethnicity. A 94% claimed accuracy rate without published bias breakdown by demographic group is an AI Act red flag. The vendor must provide its conformity assessment documentation; Akademia as deployer cannot proceed on a vendor's marketing claims.

**ePrivacy check:**
Yes — the proctoring client software accesses the candidate's terminal equipment (webcam, microphone, keyboard) and stores or processes data from those devices. This is precisely the activity regulated by Article 5(3) of the ePrivacy Directive. Prior, specific, informed, and freely given consent is required before the software accesses the device. The critical problem: in this scenario, the exam is compulsory for university admission or professional licensing. Consent obtained as a condition of taking the exam is not freely given under the GDPR/ePrivacy definition — the candidate has no genuine alternative. ePrivacy consent requirements cannot be overridden by any GDPR lawful basis including legitimate interests. If ePrivacy consent is invalid, the entire data collection is unlawful at the point of collection.

**Data Act check:**
Not applicable. The scenario does not involve connected products, industrial IoT, smart devices, or cloud-switching provisions covered by the Data Act. The proctoring system is a software service, not a connected product generating machine data. No Data Act obligations arise.

---

## Section 2: Client Recommendation Memo

**CONFIDENTIAL ADVISORY NOTE**
**To:** Management Team, Akademia Language Institute
**From:** AI & Privacy Consultant
**Re:** AI Proctoring System — GDPR Compliance Assessment
**Date:** May 2026

---

**Bottom Line: Go with Conditions — but the conditions are substantial, and launch without them is not legally permissible.**

The AI proctoring system you are considering processes biometric data from EU residents, triggers automated decisions with direct financial consequences, and routes all of this to a US vendor without a confirmed legal transfer mechanism. None of the foundational compliance prerequisites are currently in place. The system cannot go live under present conditions. However, with the right remediation steps taken in the right sequence, a compliant deployment is achievable. Here is what must happen before a single test session runs.

---

**Top Three Actions — Sequenced**

**Action 1: Establish the legal infrastructure before any data flows.**
This means two things happening in parallel. First, execute a Data Processing Agreement with the US edtech vendor that is GDPR-compliant and contains Standard Contractual Clauses as the international transfer mechanism. Verify whether the vendor is certified under the EU-US Data Privacy Framework — if so, update the DPA accordingly, but maintain SCCs as a fallback given the DPF's legal fragility. Do not allow the vendor to access any candidate data until this is signed. Second, conduct a Transfer Impact Assessment to document whether US surveillance law exposure (FISA Section 702) materially undermines the protection the SCCs are supposed to provide. This assessment must be in writing and on file before launch.

**Action 2: Complete the DPIA before go-live — this is mandatory, not optional.**
A DPIA is legally required in this scenario. Continuous biometric monitoring of 200+ candidates, combined with automated decisions that forfeit €280 and exclude individuals for three months, is exactly the profile of high-risk processing that GDPR Article 35 was designed to govern. The DPIA must assess the residual risks after mitigation and document measures to address them. If residual risks remain high after the DPIA, you are required to consult the BayLDA before proceeding. Build eight to twelve weeks into your project timeline for this step. Running the DPIA after the first exam session is not compliant and will not protect you in the event of a candidate complaint.

**Action 3: Redesign the human review process and establish the lawful basis before the exam.**
The current 30-second review window during a live exam does not satisfy Article 22's requirement for meaningful human intervention. This is not a procedural detail — it is the central legal vulnerability of the entire system. If challenged by a candidate or a regulator, a rubber-stamp review will not hold. Replace the live-exam review with a structured post-exam appeals process: candidates are notified of a flag after the session, given access to the evidence, and reviewed by a proctor with adequate time and a documented decision framework. Separately, resolve the lawful basis question with legal counsel before anything else. The system processes biometric data, which means you need both an Article 6 basis and an Article 9(2) condition. Given the compulsory nature of the exam, consent is legally problematic — candidates who must pass for professional licensing cannot freely refuse. The practical solution may be to offer a genuine in-person exam alternative, which would make the choice to use the online proctored format a real opt-in rather than a forced condition.

---

**Residual Risks — Even If You Follow All Three Actions**

**Risk 1: The consent coercion problem cannot be fully resolved while the exam remains a prerequisite for professional licensing.** Even with an in-person alternative, regulators may argue that economic and geographic barriers make the alternative non-genuine. NOYB and similar privacy advocates have successfully challenged "choice architectures" that nominally provide an alternative but make the compliant option substantially harder. This is a structural legal risk that remains regardless of your DPA or DPIA.

**Risk 2: A 6% false-positive rate means approximately 12 wrongly-flagged candidates per 200-person session.** Each of those candidates loses €280 and three months of time. Even with the best appeals process, you are exposed to individual complaints to the BayLDA, potential civil claims for damages under GDPR Article 82, and reputational harm in a market where word-of-mouth matters significantly. The vendor's 94% accuracy claim is unaudited and likely does not include demographic-disaggregated performance data — meaning certain groups (non-native speakers, candidates with disabilities, candidates in non-standard home environments) may face substantially higher false-positive rates.

**Risk 3: The EU-US Data Privacy Framework has been legally challenged and may be invalidated, as happened with Privacy Shield in 2020 and Safe Harbor in 2015.** If the DPF is struck down while you are using it as your transfer mechanism, you revert to SCCs — which is manageable if they are already in place, but creates immediate compliance exposure if they are not. Do not treat DPF certification as a permanent solution; maintain SCCs in parallel from day one.

---

*This note is based on the information provided. It is an advisory assessment, not a legal opinion. Akademia Language Institute should engage qualified data protection counsel before implementation.*

---

## Phase 4: Peer Review Rubric (Partner Reference)

| Criterion | Score 1–3 | Comment Prompt |
|---|---|---|
| Clear bottom-line recommendation | — | Is the go/go-with-conditions/stop verdict stated in the first paragraph with a one-sentence reason? |
| Lawful basis selection is justified | — | Is the Article 6 basis for each purpose specified and reasoned? Is the Article 9(2) condition addressed? Is the coercion problem with consent acknowledged? |
| Top actions are specific and sequenced | — | Are the three actions concrete (named vendor, named authority, named process), ordered (not a flat list), and actionable without further interpretation? |
| Residual risks are named honestly | — | Do the residual risks identify genuine, unresolved problems — or are they generic boilerplate? Does the 6% false-positive figure appear? |
| Law stacking is addressed (AI Act / ePrivacy) | — | Does the memo reference both the AI Act tier and the ePrivacy issue with device access? Is the Digital Omnibus status correctly characterized as provisional for AI, and in trilogue for GDPR/ePrivacy? |

**Reviewer note (client voice):** After reviewing this memo, respond in 2–3 sentences as the client: either accept the recommendation, flag one concern, or request that one section be reconsidered.