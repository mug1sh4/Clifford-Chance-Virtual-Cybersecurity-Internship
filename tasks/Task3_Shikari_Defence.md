# 🧩 Task 3 — Shikari Inc. Defence Strategy

## ⚙️ Foreword
**Shikari Inc.**, an EU-based data centre operator, experienced a cyber incident that exposed data belonging to **Ludens Inc.**, a diagnostics company.  
Ludens alleged:
1. **Breach of confidence** — disclosure of commercial and technical know-how.  
2. **GDPR violation** — unauthorized access to patient health data.

This note outlines **defensive strategies** for Shikari to resist both claims.

---

## 🧠 Executive Summary

- The data breach may not constitute a confidentiality breach if Ludens’ information was already public (e.g., patents).  
- Anonymized health data may fall outside GDPR’s definition of personal data.  
- Ludens is likely the **data controller**, while Shikari acts as **data processor** under Art. 28 GDPR.  
- Shikari’s liability depends on whether it breached contractual or statutory duties and whether due diligence was exercised.  
- Ludens bears the burden of proving loss and causation.

---

## ⚖️ Defensive Strategy

### 1️⃣ Breach of Confidence Claim

#### Claim Summary
Ludens argues that Shikari failed to prevent unauthorized access to proprietary commercial and technical data, breaching confidentiality obligations.

#### Shikari’s Possible Defences
- **Information not confidential**:  
  - Patented data is already public once published by patent offices.  
  - Basic financial or marketing information may not have commercial secrecy value.
- **No contractual duty**:  
  - Review colocation contract — Shikari may have only been obliged to host, not guarantee confidentiality.
- **Reasonable care exercised**:  
  - Shikari’s facilities meet **“Rating 4” business continuity certification** (99.995% uptime).  
  - If robust security protocols existed, negligence cannot be assumed.
- **No proven loss**:  
  - Ludens must demonstrate financial or competitive damage.

#### Next Steps
- Review colocation and data processing agreements.  
- Collect evidence of Shikari’s security certifications and audit reports.  
- Investigate the breach cause and determine if Ludens’ security measures contributed to exposure.

---

### 2️⃣ Data Protection Claim

#### Claim Summary
Ludens alleges Shikari violated **GDPR Art. 5(1)(f)** by failing to protect patient health data.

#### Shikari’s Possible Defences
- **Data not “personal”**:  
  - If health data was anonymized and aggregated, GDPR does not apply (Art. 4(1)).  
- **Shikari as data processor**:  
  - Ludens determines purpose and means of data processing — Shikari merely stores data.  
  - Responsibility for lawful processing and protection lies with the **controller (Ludens)**.  
- **Compliance with Art. 28 GDPR**:  
  - If Shikari followed Ludens’ written instructions, it fulfilled its duty of care.
- **Burden of proof**:  
  - Ludens must show that Shikari’s conduct, not external hacking, caused the unauthorized access.

#### Next Steps
- Obtain and review data processing agreement.  
- Confirm security controls (encryption, access logs, certifications).  
- Assess whether Ludens’ anonymization process left data identifiable.  
- Coordinate with digital forensics for incident report.

---

## 💡 Key Learnings
- Clearly define **controller–processor responsibilities** in contracts.  
- Maintain strong cybersecurity documentation to demonstrate diligence.  
- Public information (e.g., patents) cannot form the basis of confidentiality claims.

---

## 🌍 Application in Kenya
Under Kenya’s **Data Protection Act (2019)**:
- Controllers must ensure processors handle data securely.  
- Processors must act only on documented instructions (similar to Art. 28 GDPR).  
- Kenyan data centres can adopt EU-standard service agreements to allocate responsibilities clearly.  
This promotes accountability and limits liability during data breaches.

---

## ✅ Conclusion
Shikari’s defence rests on proving diligence, absence of contractual breach, and clarifying data controller boundaries.  
Proactive documentation and transparent cooperation with authorities will strengthen its position both legally and reputationally.
