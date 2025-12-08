```markdown
# Workflow DAG and Visualizations

Use the following commands to visualize your workflow:

```bash
snakemake --dag | dot -Tpng > dag.png
snakemake --rulegraph | dot -Tpng > rulegraph.png
snakemake --filegraph | dot -Tpng > filegraph.png