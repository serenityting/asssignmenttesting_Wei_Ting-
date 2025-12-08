# Workflow Steps Overview

1. **Data Collection:** Gathering raw sequencing files.
2. **Quality Control:** Using FastQC to assess data quality.
3. **Read Alignment:** Mapping reads to a reference genome.
4. **Variant Calling:** Detecting genetic variants.
5. **Annotation:** Adding functional information.
6. **Filtering:** Selecting high-confidence variants.
7. **Database Matching:** Comparing with known variant databases.
8. **Results Interpretation:** Biological insight and reporting.

Each step is automated with Snakemake, ensuring reproducibility and scalability.