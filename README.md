# PrismaLab4


# LAB 4: Systematic Bibliographic Data Collection, Export and Deduplication

## 1. Research Context

**Research title:**

*Digital Twins and Extended Reality for Smart Teacher Training: Generative AI Agents, Multimodal Feedback and Adaptive Recommendation Systems.*

### Objective

The objective of Lab 4 is to collect scientific references systematically from the selected databases, document the search process, export bibliographic records and prepare a unified dataset for screening.

The collection process follows the research protocol established in Labs 1, 2 and 3. It focuses on studies concerning digital twins, extended reality (XR), teacher training, generative AI agents, multimodal feedback and adaptive recommendation systems.

### Selected databases

Only the following two databases are included in this review:

- Scopus
- Web of Science (WoS)

IEEE Xplore, ACM Digital Library and OpenAlex are not included in the current search protocol.

### Reference management tool

**Rayyan** was used to manage the collected references and support the deduplication process.

---

## 2. Search Strategy Adaptation

The search strategy developed in Lab 3 was adapted to the syntax of Scopus and Web of Science.

The search focuses on four principal concepts:

1. Digital twins and related technologies.
2. Extended reality and immersive environments.
3. Teacher training and teacher professional development.
4. Artificial intelligence, including generative AI agents, multimodal feedback and adaptive recommendation systems.

### 2.1 Scopus Search

Scopus uses the `TITLE-ABS-KEY` field to search titles, abstracts and author keywords.

**Search query:**

```text
TITLE-ABS-KEY(
  ("digital twin" OR "digital twins" OR "virtual twin" OR "digital replica")
  AND
  ("extended reality" OR XR OR "virtual reality" OR VR
   OR "augmented reality" OR AR OR "mixed reality" OR MR
   OR "immersive environment" OR "immersive learning")
  AND
  ("teacher training" OR "teacher education"
   OR "teacher professional development"
   OR "pre-service teacher" OR "in-service teacher"
   OR "teacher preparation")
  AND
  ("artificial intelligence" OR "generative AI"
   OR "large language model" OR "AI agent"
   OR "intelligent agent" OR "multi-agent system"
   OR "multimodal feedback" OR "adaptive recommendation"
   OR "recommendation system")
)
```

**Important:** If this focused query returns too few relevant studies, I will also consider the broader search strategy developed in Lab 3. This broader strategy combines teacher training with digital twin or XR concepts without requiring AI-related terms.

This approach helps avoid missing relevant teacher-training studies that do not explicitly mention artificial intelligence.

### 2.2 Web of Science Search

Web of Science uses the `TS` field to search its Topic fields.

**Search query:**

```text
TS=(
  ("digital twin" OR "digital twins" OR "virtual twin" OR "digital replica")
  AND
  ("extended reality" OR XR OR "virtual reality" OR VR
   OR "augmented reality" OR AR OR "mixed reality" OR MR
   OR "immersive environment" OR "immersive learning")
  AND
  ("teacher training" OR "teacher education"
   OR "teacher professional development"
   OR "pre-service teacher" OR "in-service teacher"
   OR "teacher preparation")
  AND
  ("artificial intelligence" OR "generative AI"
   OR "large language model" OR "AI agent"
   OR "intelligent agent" OR "multi-agent system"
   OR "multimodal feedback" OR "adaptive recommendation"
   OR "recommendation system")
)
```

The two database queries are conceptually equivalent, but their search fields and indexing systems are not identical. Therefore, differences in the results are expected.

---

## 3. Search Filters

The following filters are based on the research protocol established in Lab 2.

| Filter | Selection |
|---|---|
| Publication period | 2015–2026 |
| Languages | English and French |
| Document types | Peer-reviewed journal articles and full conference papers |
| Population | Pre-service and in-service teachers |
| Research context | Teacher training and professional development |
| Main technologies | Digital twins, XR and immersive environments |
| Additional dimensions | AI agents, multimodal feedback and adaptive recommendations |

The filters must be applied consistently where the database provides equivalent options.

The publication period and language filters should not replace the eligibility assessment. A study must still satisfy the inclusion and exclusion criteria established in Lab 2.

---

## 4. Systematic Search Documentation

For reproducibility, every executed search must be recorded separately.

### Search Tracking Table

| Database | Search date | Exact query / version | Filters applied | Number of results | Export format | Export filename |
|---|---|---|---|---|---|---|
| Scopus | | | | | | |
| Web of Science | | | | | | |
| Scopus, broader query if used | | | | | | |
| Web of Science, broader query if used | | | | | | |

For each search, I will preserve:

- The database name.
- The exact search date.
- The complete query as executed.
- The filters applied.
- The number of records returned.
- The export format.
- The exported file name.

If a query is modified, the new search will be documented as a separate search entry rather than replacing the original record.

### Recommended Export Formats

- Scopus: CSV or RIS.
- Web of Science: RIS or CSV.

Where possible, I will export full available bibliographic information, including titles, authors, abstracts, publication years, source titles, DOIs and author keywords.

I will also preserve the original export files without modifying them.

---

## 5. Reference Import into Rayyan

Rayyan was used to organize the collected references and prepare them for the screening stage.

### Import Procedure

1. Access the Rayyan platform.
2. Open the systematic review project.
3. Import the bibliographic files exported from Scopus and Web of Science.
4. Check that the references from both databases have been imported.
5. Verify that the titles, authors, publication years and available abstracts are correctly displayed.
6. Use Rayyan's duplicate-detection functionality to identify potential duplicate records.

### Organization of References

The references originate from two databases:

- Scopus.
- Web of Science.

It is important to preserve the original database source for each record whenever this information is available.

This makes it possible to document the contribution of each database and explain the bibliographic collection process.

---

## 6. Dataset Structure and Metadata

The raw bibliographic dataset should contain standardized fields to facilitate screening and later analysis.

| Field | Description |
|---|---|
| `id` | Unique identifier assigned to the record |
| `title` | Publication title |
| `authors` | Authors of the publication |
| `year` | Publication year |
| `source` | Original database: Scopus or Web of Science |
| `doi` | Digital Object Identifier, if available |
| `abstract` | Publication abstract |
| `keywords` | Author keywords and available indexed keywords |
| `document_type` | Journal article or full conference paper |
| `language` | Publication language |
| `source_title` | Journal or conference proceedings title |

The DOI should be used as a preferred identifier when available. When it is missing, the title and author information can help identify records.

### Data Preservation

Three versions of the bibliographic data should be distinguished:

1. **Original records:** the untouched exports from Scopus and Web of Science.
2. **Imported records:** the references imported into Rayyan.
3. **Deduplicated records:** the records remaining after duplicate identification and verification.

Keeping these versions separate ensures traceability throughout the review.

---

## 7. Deduplication Using Rayyan

Deduplication is necessary because the same scientific publication may be indexed in both Scopus and Web of Science.

If the same article appears in both databases, it should normally be counted once in the final set of unique records.

### Deduplication Procedure

1. Import the Scopus and Web of Science records into Rayyan.
2. Run the duplicate-detection function.
3. Examine the pairs or groups of potential duplicates.
4. Compare titles, authors, publication years and DOIs.
5. Confirm whether the records refer to the same publication.
6. Resolve duplicate records while retaining the appropriate bibliographic information.
7. Preserve the original exports and document the deduplication results.

### Types of Duplicates

**Exact duplicates:**

Records with the same DOI or identical bibliographic information.

**Potential or fuzzy duplicates:**

Records with slightly different titles, author formatting or metadata but which may describe the same publication.

### Important Considerations

- Do not automatically remove records without checking them.
- Two publications with similar titles may represent different studies.
- Conference and journal versions should be examined carefully.
- If a conference paper and a later journal article report the same research, document their relationship rather than automatically treating them as identical.
- Keep a record of the number of duplicates identified and removed.

### Deduplication Documentation

| Indicator | Number |
|---|---|
| Total records imported into Rayyan | |
| Duplicate records identified | |
| Duplicates confirmed and removed | |
| Records remaining after deduplication | |
| Potential duplicates requiring manual verification | |

---

## 8. Control and Quality Verification

Before proceeding to Lab 5 (Screening), the bibliographic dataset must be checked for consistency.

The following aspects should be verified:

- [ ] All records have a publication title.
- [ ] Publication years are available where possible.
- [ ] Authors are correctly imported where available.
- [ ] DOI information is preserved where available.
- [ ] Abstracts are available where provided by the database.
- [ ] The original database source is identifiable.
- [ ] Duplicate records have been reviewed.
- [ ] The original export files have been preserved.
- [ ] The number of records before and after deduplication has been documented.

### Metadata Problems

Some references may have incomplete metadata, such as missing abstracts, DOIs or author information.

These records should not automatically be excluded at this stage. Missing information should be documented and, where necessary, checked against the publisher's page or another reliable bibliographic source.

The eligibility of these studies will be assessed during the screening process.

---

## 9. Questions of Verification

### Question 1: Comparison of Scopus and Web of Science Results

The number of results obtained from Scopus and Web of Science may differ because the two databases do not have exactly the same coverage.

Scopus and Web of Science index different collections of journals and conference proceedings. They also use different indexing policies, metadata structures and search mechanisms.

Consequently, even when similar search queries and filters are applied, the number of retrieved records may not be identical.

**My observations:**

....................................................................................

....................................................................................

### Question 2: Explanation of Differences Between Databases

Differences between databases can be explained by several factors:

- Different publication coverage.
- Different indexing and metadata policies.
- Differences in the fields searched.
- Variations in keyword indexing.
- Differences in the interpretation of search operators.
- Different update schedules.

For example, Scopus uses `TITLE-ABS-KEY`, whereas Web of Science uses `TS`. Although these fields overlap, they are not identical.

**My observations:**

....................................................................................

....................................................................................

### Question 3: Data Quality

Some bibliographic records may contain incomplete metadata, including missing abstracts, DOIs, publication years or author information.

These problems can result from differences in database coverage or the metadata supplied by publishers.

I will document incomplete records and verify important missing information whenever possible. I will not exclude a publication solely because one optional metadata field is missing.

**My observations:**

....................................................................................

....................................................................................

---

## 10. Practical Challenges

### Challenge 1: Identify Publications Indexed in Both Databases

Identify three publications that appear in both Scopus and Web of Science.

| Publication title | DOI | Scopus | Web of Science | Duplicate confirmed |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

This exercise helps demonstrate why deduplication is necessary before screening.

### Challenge 2: Identify Publications Missing from One Database

Identify one relevant publication available in Scopus but not found in Web of Science, or vice versa.

**Publication title:**

....................................................................................

**Database in which it was found:**

....................................................................................

**Possible explanation:**

....................................................................................

Possible explanations include differences in database coverage, publication indexing, document types or indexing dates.

---

## 11. PRISMA 2020 Record Tracking

The collection and deduplication process will contribute to the PRISMA 2020 flow diagram.

The following information must be recorded:

| PRISMA information | Number |
|---|---|
| Records identified from Scopus | |
| Records identified from Web of Science | |
| Total records identified | |
| Duplicate records removed | |
| Records remaining after deduplication | |
| Records ready for title and abstract screening | |

The original records and deduplication log should be retained to ensure that every stage can be traced.

PRISMA 2020 is a reporting guideline. Maintaining these records supports transparent reporting of the review process.

---

## 12. What I Learned

Through Lab 4, I learned how to:

- Adapt a bibliographic search strategy to Scopus and Web of Science.
- Apply consistent search filters based on the research protocol.
- Document search dates, queries, filters and result counts.
- Export bibliographic references using standardized formats.
- Import and organize references in Rayyan.
- Identify and verify duplicate publications.
- Preserve original bibliographic records.
- Prepare a dataset suitable for the screening stage.
- Maintain a transparent record of the identification and deduplication process.

---

## 13. Next Steps: Lab 5

Lab 5 will focus on screening the collected publications using their titles and abstracts.

The next steps are:

1. Finalize the verification of potential duplicates in Rayyan.
2. Preserve the original bibliographic exports.
3. Record the number of unique records remaining.
4. Apply the inclusion and exclusion criteria established in Lab 2.
5. Screen titles and abstracts to identify potentially relevant studies.
6. Document exclusion decisions and their reasons.

The screening process will focus on the research questions established for this review:

- **RQ1:** Which architectures, technologies and modelling approaches are used to develop smart classroom digital twins incorporating XR?
- **RQ2:** How are immersive environments and digital twins used to develop teaching and professional skills in initial and continuing teacher training?
- **RQ3:** How are generative AI agents and multi-agent systems integrated into immersive environments to simulate teaching interactions?
- **RQ4:** Which multimodal analysis techniques are used to assess teachers' behaviour and performance and generate automatic feedback?
- **RQ5:** Which adaptive recommendation approaches are proposed to personalise teacher training, and what evidence supports their effectiveness?

---

## 14. Final Remarks

Lab 4 establishes the bibliographic foundation of the systematic literature review.

By using Scopus and Web of Science as the selected scientific databases and Rayyan for reference management and deduplication, the collection process remains consistent with the research protocol.

The resulting deduplicated dataset will serve as the starting point for Lab 5, where the collected publications will be assessed for relevance through title and abstract screening.
