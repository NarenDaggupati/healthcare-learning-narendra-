\# C-CDA vs. FHIR Comparison



\## 1. Introduction



C-CDA (Consolidated Clinical Document Architecture) and FHIR (Fast Healthcare Interoperability Resources) are healthcare interoperability standards developed by HL7 to support the exchange of healthcare information between different systems.



\## 2. Technical Comparison



| Feature | C-CDA | FHIR |

|---|---|---|

| Architecture | Document-based | Resource-based |

| Data format | XML | JSON, XML, RDF/Turtle |

| Root structure in generated files | ClinicalDocument | Bundle |

| Data organization | Clinical sections | Individual resources |

| Data exchange | Clinical documents | Resources, bundles and APIs |

| REST API support | Not defined by C-CDA itself | Supported |

| Validation | Schemas and templates | StructureDefinitions and profiles |

| Common use | Clinical summaries | Application integration and data exchange |



\## 3. Practical File Comparison



Both files were generated using Synthea for the same synthetic patient.



| Attribute | C-CDA | FHIR |

|---|---|---|

| Patient name | Walton167 Maggio310 | Walton167 Maggio310 |

| Gender | M | male |

| Date of birth | 19650123122210 | 1965-01-23 |

| File size | 709,191 bytes | 3,452,713 bytes |

| Organization | 11 clinical sections | 19 resource types |

| Total resources | Not applicable | 1,032 |



Both files contain the same synthetic patient identifier.



\## 4. C-CDA Clinical Sections



The following 11 sections were extracted using PowerShell and XPath:



1\. Allergies

2\. Medications

3\. Diagnostic Results

4\. Problems

5\. Surgeries

6\. Encounters

7\. Vital Signs

8\. Immunizations

9\. Plan of Care

10\. Social History

11\. Functional Status



\## 5. FHIR Resource Analysis



| Resource Type | Count |

|---|---:|

| Observation | 402 |

| Procedure | 159 |

| DiagnosticReport | 105 |

| ExplanationOfBenefit | 61 |

| Claim | 61 |

| Encounter | 43 |

| DocumentReference | 43 |

| SupplyDelivery | 41 |

| Condition | 37 |

| MedicationRequest | 18 |

| Immunization | 13 |

| Medication | 12 |

| MedicationAdministration | 12 |

| Device | 9 |

| ImagingStudy | 8 |

| CareTeam | 3 |

| CarePlan | 3 |

| Provenance | 1 |

| Patient | 1 |

| \*\*Total\*\* | \*\*1,032\*\* |



\## 6. Clinical Data Mapping



| C-CDA Section or Element | Corresponding FHIR Resources |

|---|---|

| recordTarget | Patient |

| Allergies | AllergyIntolerance |

| Medications | Medication, MedicationRequest, MedicationAdministration |

| Diagnostic Results | Observation, DiagnosticReport |

| Problems | Condition |

| Surgeries | Procedure |

| Encounters | Encounter |

| Vital Signs | Observation |

| Immunizations | Immunization |

| Plan of Care | CarePlan |

| Social History | Observation, Condition |

| Functional Status | Observation |



These are conceptual mappings rather than exact one-to-one transformations.



\## 7. PowerShell Commands Used



\### Extract C-CDA Section Titles



```powershell

$ccda.SelectNodes("//\*\[local-name()='section']/\*\[local-name()='title']") | Select-Object -ExpandProperty InnerText

```



\### Count FHIR Resources



```powershell

$fhir.entry.resource |

Group-Object resourceType |

Sort-Object Count -Descending |

Select-Object Count, Name |

Format-Table -AutoSize

```



\### Extract C-CDA Allergy Information



```powershell

$ccda.SelectNodes("//\*\[local-name()='section']\[\*\[local-name()='title']='Allergies']/\*\[local-name()='text']") | Select-Object -ExpandProperty InnerText

```



\## 8. Allergy Information Comparison



The C-CDA document contained the following statement:



"There are no current allergies at the time of this document's creation."



The FHIR Bundle contained zero AllergyIntolerance resources.



This exercise demonstrated that missing resources and explicitly documented absence of clinical conditions are not necessarily equivalent.



\## 9. Real-World Healthcare Use Cases



\### C-CDA



\- Patient transfer between hospitals

\- Clinical summary exchange

\- Discharge summaries

\- Continuity of care



\### FHIR



\- Electronic health record integration

\- Patient-facing applications

\- REST API-based healthcare data exchange

\- Laboratory result retrieval

\- Healthcare analytics and automation



\## 10. Key Learnings



\- C-CDA follows a document-based architecture.

\- FHIR follows a resource-based architecture.

\- Both standards support standardized clinical terminology.

\- XPath can extract information from XML documents.

\- PowerShell can parse and analyze FHIR JSON resources.

\- Missing clinical information must be interpreted carefully.



\## Conclusion



Through this hands-on exercise, I gained practical experience generating, parsing, analyzing and comparing C-CDA and FHIR healthcare data using Synthea and PowerShell.



All patient data used in this exercise is synthetic. Formal standards conformance validation was not performed.

