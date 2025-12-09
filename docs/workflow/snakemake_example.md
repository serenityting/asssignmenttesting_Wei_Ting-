# Snakemake Workflow Example

```python
# Snakefile

    rule all:
    input:
        expand("results/fastqc/{sample}_1_fastqc.html", sample=SAMPLES),
        expand("results/fastqc/{sample}_2_fastqc.html", sample=SAMPLES)


    rule fastqc:
    input:
        R1 = "../data/{sample}_1.fastq.gz",
        R2 = "../data/{sample}_2.fastq.gz"
    output:
        html1 = "results/fastqc/{sample}_1_fastqc.html",
        html2 = "results/fastqc/{sample}_2_fastqc.html"
    threads: 2
    conda: "envs/fastqc.yaml"
    shell:
        "fastqc {input.R1} {input.R2} -o results/fastqc/ -t {threads}"
        ```