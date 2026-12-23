\# Synthea Patient Data Generation



\## 1. What is Synthea?



Synthea is an open-source synthetic patient generator that produces realistic but fictional healthcare records for healthcare application development, testing, research and interoperability practice.



\## 2. Prerequisites



\- Windows operating system

\- Java 17

\- Windows PowerShell

\- Synthea JAR file



\## 3. Verify Java Installation



```powershell

java -version

```



Java 17 was successfully installed and verified.



\## 4. Verify Synthea



```powershell

java -jar synthea-with-dependencies.jar -h

```



This command displays the available Synthea command-line options.



\## 5. Generate Synthetic Patient Data



```powershell

java -jar synthea-with-dependencies.jar -p 1 --exporter.fhir.export=true --exporter.ccda.export=true --exporter.baseDirectory=./day02-output/

```



\### Command Parameters



| Parameter | Description |

|---|---|

| -p 1 | Generate one patient |

| exporter.fhir.export=true | Enable FHIR export |

| exporter.ccda.export=true | Enable C-CDA export |

| exporter.baseDirectory | Specify the output directory |



\## 6. Generated Patient Details



| Attribute | Value |

|---|---|

| Patient name | Walton167 Maggio310 |

| Gender | Male |

| Date of birth | January 23, 1965 |

| City | Dracut |

| State | Massachusetts |

| Patient ID | b30870ba-5e57-feb0-0c0d-5223d418fa3e |



\## 7. Generated Files



| Format | File size |

|---|---|

| C-CDA XML | 709,191 bytes |

| FHIR JSON | 3,452,713 bytes |



\## 8. What is UUID?



UUID stands for Universally Unique Identifier. It is a 128-bit identifier designed to uniquely identify records across different systems.



A UUID can be generated in PowerShell using:



```powershell

\[guid]::NewGuid()

```



In healthcare systems, unique identifiers help distinguish patients, encounters, observations and other records.



The generated C-CDA and FHIR files contain the same Synthea patient identifier.



\## 9. Clinical Terminology Systems



| Terminology | Purpose | Example |

|---|---|---|

| SNOMED CT | Clinical conditions and findings | 714628002 - Prediabetes |

| LOINC | Laboratory tests and observations | 4548-4 - Hemoglobin A1c |

| RxNorm | Standardized medication terminology | 311700 - Midazolam |



\## 10. Practical Results



\- Successfully generated one synthetic patient.

\- Exported C-CDA XML and FHIR JSON files.

\- Identified 11 C-CDA clinical sections.

\- Extracted 19 FHIR resource types.

\- Analyzed 1,032 FHIR resources.

\- Practiced healthcare terminology and patient identification.



\## Conclusion



Synthea provides a practical environment for learning healthcare interoperability without using real patient records. This exercise helped me understand healthcare data generation, clinical terminology, patient identifiers and structured healthcare data formats.

