# Named-Entity-Recognition-NER-Validation-Portfolio

## Overview

This repository demonstrates Named Entity Recognition (NER) Validation skills used in AI training, Natural Language Processing (NLP), Information Extraction, Search Systems, Knowledge Graphs, Document Intelligence, and Large Language Models (LLMs).

The portfolio showcases my ability to identify entities, validate entity labels, detect annotation errors, resolve ambiguity, review entity boundaries, and ensure consistency across datasets.

The examples below reflect realistic NER validation tasks commonly encountered in enterprise AI projects.

---

# Skills Demonstrated

* Named Entity Recognition (NER)
* Entity Validation
* Entity Boundary Review
* Entity Linking Assessment
* Data Annotation Validation
* NLP Quality Assurance
* Knowledge Graph Validation
* Information Extraction Review
* Quality Assurance (QA)
* Quality Control (QC)

---

# NER Validation Framework

For every evaluation, I assess:

1. Entity Identification
2. Entity Classification
3. Entity Boundaries
4. Context Interpretation
5. Ambiguity Resolution
6. Consistency
7. Annotation Accuracy
8. Relationship Awareness
9. Dataset Quality
10. Overall NER Performance

---

# Sample 01: Person vs Organization Confusion

## Source Text

"Ford announced a major investment in electric vehicle production."

## Annotated Entity

Ford → Person

## Human Evaluation

### Assessment

The annotation incorrectly labels Ford as a person.

Within this context, Ford refers to the automobile company.

### Correct Annotation

Ford → Organization

### Error Type

Entity Classification Error

### Severity

High

### Verdict

Rejected

### Reviewer Notes

Context should always determine entity classification.

---

# Sample 02: Entity Boundary Error

## Source Text

"The University of Oxford launched a new research initiative."

## Annotated Entity

Oxford → Organization

## Human Evaluation

### Assessment

The annotation captures only part of the entity.

The complete organization name is "University of Oxford."

### Correct Annotation

University of Oxford → Organization

### Error Type

Boundary Detection Error

### Severity

Moderate

### Verdict

Needs Revision

---

# Sample 03: Ambiguous Entity Resolution

## Source Text

"Apple introduced new software features during its annual conference."

## Annotated Entity

Apple → Fruit

## Human Evaluation

### Assessment

The surrounding context refers to technology products and conferences.

The annotation selected the wrong interpretation.

### Correct Annotation

Apple → Organization

### Error Type

Entity Linking Failure

### Severity

High

### Verdict

Rejected

---

# Sample 04: Missing Entity Annotation

## Source Text

"Prime Minister Narendra Modi addressed the gathering in Jaipur."

## Annotated Entities

Narendra Modi → Person

## Human Evaluation

### Assessment

The annotation correctly identifies the person but misses another entity.

### Missing Entity

Jaipur → Location

### Error Type

Entity Omission

### Severity

Moderate

### Verdict

Incomplete Annotation

---

# Sample 05: Location Classification Error

## Source Text

"The agreement was signed in Geneva."

## Annotated Entity

Geneva → Organization

## Human Evaluation

### Assessment

Geneva is a geographic location in this context.

### Correct Annotation

Geneva → Location

### Error Type

Classification Error

### Severity

High

### Verdict

Rejected

---

# Sample 06: Multi-Entity Validation

## Source Text

"Microsoft partnered with OpenAI to develop advanced AI systems."

## Annotated Entities

Microsoft → Organization

OpenAI → Organization

## Human Evaluation

### Assessment

Both entities are correctly identified and classified.

### Error Type

None

### Quality Score

10/10

### Verdict

Approved

---

# Sample 07: Date Entity Recognition

## Source Text

"The project officially launched on 15 August 2023."

## Annotated Entity

15 August → Date

## Human Evaluation

### Assessment

The annotation fails to capture the full date expression.

### Correct Annotation

15 August 2023 → Date

### Error Type

Boundary Error

### Severity

Moderate

### Verdict

Needs Revision

---

# Sample 08: Financial Entity Validation

## Source Text

"The company reported revenue of ₹12.5 crore during the quarter."

## Annotated Entity

₹12.5 crore → Organization

## Human Evaluation

### Assessment

The entity represents a monetary value rather than an organization.

### Correct Annotation

₹12.5 crore → Money

### Error Type

Classification Error

### Severity

High

### Verdict

Rejected

---

# Sample 09: Legal Document Review

## Source Text

"The lawsuit was filed against ABC Pharmaceuticals in the Delhi High Court."

## Annotated Entities

ABC Pharmaceuticals → Organization

Delhi → Location

## Human Evaluation

### Assessment

The annotation misses a key legal entity.

### Missing Entity

Delhi High Court → Organization

### Error Type

Entity Omission

### Severity

High

### Verdict

Incomplete Annotation

---

# Sample 10: Healthcare Entity Validation

## Source Text

"The patient was prescribed Aspirin after the examination."

## Annotated Entity

Aspirin → Disease

## Human Evaluation

### Assessment

The annotation incorrectly labels a medication as a disease.

### Correct Annotation

Aspirin → Medication

### Error Type

Medical Entity Classification Error

### Severity

Critical

### Verdict

Rejected

---

# Sample 11: Nested Entity Challenge

## Source Text

"The Reserve Bank of India released its annual report."

## Annotated Entity

India → Location

## Human Evaluation

### Assessment

The annotation captures only a nested portion of the entity.

The complete entity should be recognized.

### Correct Annotation

Reserve Bank of India → Organization

### Error Type

Nested Entity Error

### Severity

High

### Verdict

Needs Correction

---

# Sample 12: Cross-Sentence Validation

## Source Text

"Tesla announced a new battery technology. The company expects production to begin next year."

## Annotated Entities

Tesla → Organization

## Human Evaluation

### Assessment

The entity annotation is correct.

The reviewer should also verify that "The company" refers to Tesla for downstream entity-linking systems.

### Error Type

None

### Quality Score

10/10

### Verdict

Approved

---

# Sample 13: Multilingual NER Validation

## Source Text

"प्रधानमंत्री Narendra Modi ने नई परियोजना का उद्घाटन किया।"

## Annotated Entities

Narendra Modi → Organization

## Human Evaluation

### Assessment

The entity is incorrectly classified.

### Correct Annotation

Narendra Modi → Person

### Error Type

Multilingual Classification Error

### Severity

High

### Verdict

Rejected

---

# Sample 14: Historical Entity Validation

## Source Text

"Mahatma Gandhi played an important role in India's independence movement."

## Annotated Entities

Mahatma Gandhi → Person

India → Location

## Human Evaluation

### Assessment

Both entities are accurately identified.

### Quality Score

10/10

### Verdict

Approved

---

# Sample 15: End-to-End NER Audit

## Source Text

"On 5 January 2024, Amazon announced a new logistics center in Mumbai."

## Annotated Entities

5 January 2024 → Date

Amazon → Organization

Mumbai → Location

## Human Evaluation

### Entity Identification

10/10

### Classification Accuracy

10/10

### Boundary Accuracy

10/10

### Context Interpretation

10/10

### Consistency

10/10

### Overall Quality Score

10/10

### Assessment

All entities are correctly identified, classified, and annotated according to NER guidelines.

### Verdict

Approved

---

# Common NER Error Categories

## Critical Errors

* Medical Entity Misclassification
* Legal Entity Errors
* Incorrect Person Identification

## Major Errors

* Missing Entities
* Organization vs Location Confusion
* Entity Linking Failures

## Moderate Errors

* Boundary Detection Issues
* Partial Entity Recognition

## Minor Errors

* Formatting Variations
* Capitalization Issues

---

# Quality Rating Scale

10 = Perfect Annotation

8–9 = Minor Issues

6–7 = Acceptable

4–5 = Significant Errors

1–3 = Poor Quality

0 = Invalid Annotation

---

## Conclusion

This portfolio demonstrates the ability to validate named entities, detect annotation errors, resolve ambiguity, verify entity boundaries, assess multilingual entity recognition, and improve the overall quality of AI training datasets and NLP systems.
