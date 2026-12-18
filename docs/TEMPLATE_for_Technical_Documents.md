**IHDEA Template for Technical Documents**: *([https\://doi.org/10.5281/zenodo.25388433](https://doi.org/10.5281/zenodo.25388433))* 

*Companion template referenced in §2.3 and Appendix A.1 of the IHDEA Standards Process ([https\://doi.org/10.5281/zenodo.23542955](https://doi.org/10.5281/zenodo.23542955))*

# **How to use this template**

This template (source on Google Docs: [IHDEA\_Template\_for\_Standards\_Documents](https://docs.google.com/document/d/1oBkRdsyMQX-e0jeeMCDqh3ToXiygVyDM8PsM0CMCl-4/edit?usp=sharing))  is the editable authoring template required by the IHDEA Standards Process. Copy everything from the “TEMPLATE STARTS HERE” page onward into a new document, delete this cover page and all instructional notes (shown in italics), and fill in each bracketed field. Retain this editable file alongside the published PDF per §2.3.1 so future editors can revise the document.

**Applies to all three document levels.** This is a single, generic template for Notes, Recommendations, and Standards. Sections and fields marked with the “RECOMMENDATION / STANDARD ONLY” banner are required only for those two levels and should be deleted entirely from a Note (per Table 1 and §3.1, a Note requires no implementers, no WG approval, and no vote).

**File naming (§2.2):** name the published files TYPE-ConciseName-I.J-YYYYMMDD, e.g. REC-ExampleSpec-1.0-20260301.pdf, where TYPE is NOTE, REC, or STD.

| Field | Note | Recommendation | Standard |
| :---- | :---- | :---- | :---- |
| Authors / Abstract / Status history | Required | Required | Required |
| Implementers / Relevant WG | — | Required (≥2 orgs) | Required (≥50% of orgs) |
| Discussion summary | — | Required | Required |
| Implementation subsections | — | Required | Required |
| Voting results | — | Required if voted as a standard and not passed | Required |
| Changelog | Required | Required | Required |

**TEMPLATE STARTS HERE — COPY FROM THIS POINT ON**

| IHDEA TECHNICAL DOCUMENT  *{Document Title}* | ![][image1] |
| :---- | :---: |

*Date of Current Draft : YYYY-MM-DD*

# **Summary**

*Front-matter block per Appendix A.1. Delete this note before publishing.*

**DOCUMENT TYPE**

*\[ NOTE  \|  RECOMMENDATION  \|  STANDARD \]*

**TITLE**

*\[Full document title\]*

**AUTHORS, ORCIDS, AFFILIATIONS**

| Name | ORCiD | Affiliation | Email |
| :---- | :---- | :---- | :---- |
| *\[Full name\]* | *\[0000-0000-0000-0000\]* | *\[IHDEA member organization with embedded ROR link\]* | *corresponding.author1@organization.org* |
| *\[Full name\]* | *\[0000-0000-0000-0000\]* | *\[IHDEA member organization with embedded ROR link\]* | *corresponding.author2@organization.org* |

**EXECUTIVE SUMMARY**

*\[One to Three paragraphs summarizing the purpose, scope, and content of this document.\]*

**DOCUMENT STATUS HISTORY**

*Record every published version with its date and status, oldest first. This is separate from the Changelog section below, which describes what changed.*

| Version | Date | Status | Approved by |
| :---- | :---- | :---- | :---- |
| *0.1* | *YYYY-MM-DD* | *Internal draft* | *\[author(s)\]* |
| *1.0* | *YYYY-MM-DD* | *Published for review* | *\[IHDEA WG name\]* |
| *1.5* | *YYYY-MM-DD* | *…* | *…* |
| *2.0* | *YYYY-MM-DD* | *Accepted as a Standard* | *\[IHDEAA Exec. Comm.\]* |

| RECOMMENDATION / STANDARD ONLY  —  the following two fields are required for Recommendations and Standards; omit for a Note. |
| :---- |

**IHDEA MEMBER ORGANIZATION IMPLEMENTERS**

*List every IHDEA member organization whose working implementation is cited toward the §2.1 threshold (≥2 organizations for a Recommendation; ≥50% of member organizations for a Standard, per Table 1 footnote 1). At least one cited implementation must be an openly published, OSI-licensed artifact per §2.5.*

* *\[Org A\],*  
* *\[Org B\]*  
* *…*

**RELEVANT IHDEA WORKING GROUP**

*\[Name of the IHDEA WG that approved this document per §3.2.1 / §3.3\]*

**EDITABLE SOURCE LOCATION**

*\[Link to editable source of technical document. Can be a self-referential link within the editable document.\]*

# **1\. Introduction / Technical Content**

*The substantive content of the specification, guideline, or informational material. Add subsections as needed (Motivation, Scope, Specification, Conformance, References, etc.). Renumber subsequent sections accordingly.*

* *Explain the selection of the standard type*  
* *What benefit do IHDEA organizations stand to gain from this specification, guideline, or other information?*   
* *A comparison with recommendations and developments in related working groups in the Research Data Alliance, including what gap this new piece fills.*  
* *Expected longevity of the infrastructure supporting the item;*  
* *Known costs associated with the item;*  
* *A comparison with other similar items that were considered by the group, including why this one is recommended compared to the others, what drawbacks exist, and whether the group was unanimous in its support of this item*  
* *Satisfy all content requirements of the relevant IHDEA WG.*

*\[Document body.\]*

# **2\. Discussion Summary**

**RECOMMENDATION / STANDARD ONLY  —**  required for Recommendations and Standards; omit for a Note.

*\[Link to accompanying GitHub Issue(s) for Discussion: github.com/IHDE-Alliance/technical-documents/issues/\#\]*

*Summarize the WG's discussion per Appendix A.1: major tradeoffs considered and how they were resolved, and any approaches that were proposed and rejected, with a brief rationale.*

*\[Summary of discussion, tradeoffs, and rejected ideas.\]*

# **3\. Implementation**

**RECOMMENDATION / STANDARD ONLY  —**  required for Recommendations and Standards; omit for a Note.

*Add one subsection per implementing organization, titled with that organization's name (per Appendix A.1). Per Appendix B's definition of “Implementation,” each subsection must describe what was built or adopted, confirm it is operational/accessible (or, for internal practices, in active use) at time of submission — not merely planned — and explain how it satisfies this document's requirements. Implementation is self-reported and attested to by the document's authors.*

*Briefly describe overall adoption statistics, such as the number of datasets or other products using the proposed recommendation or standard, and any examples of interoperability support for this item in existing infrastructure. Per §2.5, authors must disclose at the time of submission any known patent claims or other third-party intellectual-property encumbrances that would affect an implementer's ability to freely implement the document. If the implemented capability has a license, that license must be indicated.*

## **3.1 \[Implementing Organization A\]**

*\[What was built or adopted; operational status; link to a running service or code repository if available; how it satisfies the requirements above, intellectual property/licensing information and related disclosures.\]*

## **3.2 \[Implementing Organization B\]**

*\[What was built or adopted; operational status; link to a running service or code repository if available; how it satisfies the requirements above, intellectual property/licensing information and related disclosures.\]*

# **4\. Governance and Maintenance**

**RECOMMENDATION / STANDARD ONLY  —**  required for Recommendations and Standards; optional for a Note.

*Describe how the technical specification is maintained and evolved. Explain how changes may be proposed and incorporated.*

# **5\. Voting Results**

**RECOMMENDATION / STANDARD ONLY**

*Per §3.2.1, the final vote-result for Recommendations must simply indicate the “Passed” result. Further details are optional.*

*Per §3.3.1, the vote-result comment for Standards must include the percentage of each vote type, a description of important approving or objecting comments, and the final result. Reproduce that record from the corresponding pull request here.*

*\[Links to accompanying GitHub Pull Requests for Standards Voting History: github.com/IHDE-Alliance/technical-documents/pulls/\#\]*

| Voting body | Date | Result |
| :---- | :---- | :---- |
| *\[IHDEA WG  \|  IHDEA Executive Committee\]* | *YYYY-MM-DD* | *\[Passed  \|  Not passed\] — \[approve\]% / \[object\]% / \[abstain\]%* |

**Summary of remarks (optional for Recommendations)**

*\[Notable approving or objecting comments raised during the vote.\]*

# **6\. Changelog**

*Version history per §2.2 / Appendix A.1. Short descriptions are acceptable for minor versions; major versions and errata need more detail. Errata entries update the date only — major/minor version numbers do not change (§3.5).*

| Version | Date | Description |
| :---- | :---- | :---- |
| *1.0* | *YYYY-MM-DD* | *\[Initial published version.\]* |

[image1]: <data:image/png;base64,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>