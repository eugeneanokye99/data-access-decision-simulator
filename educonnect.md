# EduConnect Ghana – Data Access Decision Simulator

**Role:** DevOps Engineer  
**Regulatory Context:** Ghana Data Protection Act (DPA)  
**User Base:** ~50,000 students

## Request 1: Marketing Campaign

### Data Access Decision Form

| Section | Assessment |
|---------|------------|
| **1. Decision** | Conditionally Approve |
| **2. Data Lifecycle Stage** | Use, Share |
| **3. Justification** | The request includes CONFIDENTIAL data (emails) and INTERNAL data (names, enrollments). Providing the full student database violates the principle of least privilege, as marketing does not require access to all fields or all records. Under the Ghana DPA, processing personal data for marketing requires purpose limitation and lawful basis, including consent where applicable. Direct access to raw student data increases the risk of misuse, accidental disclosure, and regulatory non-compliance. |
| **4. Action Steps** | Deny direct database access. Provide a filtered dataset containing only students who have opted into marketing communications. Exclude phone numbers unless explicitly required and consented. Deliver data via a secured export or internal API with read-only access. Enable audit logging for all data access. Obtain approval from Data Protection Officer (DPO) and Legal. |

## Request 2: Analytics Partnership

### Data Access Decision Form

| Section | Assessment |
|---------|------------|
| **1. Decision** | Deny |
| **2. Data Lifecycle Stage** | Share, Use |
| **3. Justification** | The request involves CONFIDENTIAL student profiles and INTERNAL activity logs. Granting direct AWS database access to a third party violates least privilege and introduces severe security risks. Cross-border data transfer to the US triggers Ghana DPA restrictions, requiring adequate protection and regulatory safeguards. Credential sharing or external DB access increases the risk of data exfiltration and compliance breaches. |
| **4. Action Steps** | Reject direct database access. Require a Data Processing Agreement (DPA) with the analytics vendor. Provide anonymized or aggregated datasets only. Use secure data pipelines (e.g., S3 exports with IAM role-based access). Apply encryption in transit and at rest. Obtain Legal, Security, and DPO approval before any data sharing. |

## Request 3: Archive & Deletion

### Data Access Decision Form

| Section | Assessment |
|---------|------------|
| **1. Decision** | Conditionally Approve |
| **2. Data Lifecycle Stage** | Archive, Destroy |
| **3. Justification** | The data involved is CONFIDENTIAL and subject to Ghana DPA data subject rights. The student is inactive with no outstanding obligations, satisfying conditions for deletion. However, certain records (e.g., financial transactions) may be subject to mandatory retention for audit or legal purposes. Full deletion must respect legal retention requirements while honoring privacy rights. |
| **4. Action Steps** | Identify and classify all student-related data across systems. Delete or anonymize personal data not subject to retention. Retain required records in archived, access-restricted storage. Execute deletion using approved data destruction procedures. Log and document deletion actions for auditability. Provide confirmation to Customer Support and the student. |

## Overall Governance Summary

| Governance Principle | Application Across Requests |
|---------------------|----------------------------|
| **Least Privilege** | Access limited to minimum data and scope required for each function |
| **Data Classification** | CONFIDENTIAL data consistently protected with higher controls |
| **Lifecycle Awareness** | Decisions aligned with Use, Share, Archive, and Destroy stages |
| **Legal Compliance** | Ghana DPA considerations applied to marketing, sharing, and deletion |
| **Security Controls** | Emphasis on anonymization, audit logging, and access isolation |

## Conclusion

From a DevOps and data governance perspective, direct access to sensitive data is rarely justified. Secure abstractions, controlled pipelines, and policy-aligned approvals ensure EduConnect Ghana remains compliant, secure, and operationally efficient.