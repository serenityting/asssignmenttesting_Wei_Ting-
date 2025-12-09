# Workflow DAG and Visualizations

Use the following commands to visualize your workflow:

```bash
snakemake --dag | dot -Tpng > dag.png


![Workflow DAG](dag.png)


snakemake --rulegraph | dot -Tpng > rulegraph.png


![Rule Graph](rulegraph.png)


snakemake --filegraph | dot -Tpng > filegraph.png


![File Graph](filegraph.png)


### Important points:
- The **```bash** must be on a line **by itself**.
- The **```** (closing backticks) must be on a line **by itself**.
- The commands should be on separate lines inside the code block.
- Add blank lines before and after the code block for better rendering.

### Here is the **full corrected snippet**:

```markdown
# Workflow DAG and Visualizations

Use the following commands to visualize your workflow:

```bash
snakemake --dag | dot -Tpng > dag.png
snakemake --rulegraph | dot -Tpng > rulegraph.png
snakemake --filegraph | dot -Tpng > filegraph.png



### Final tip:
- Make sure **no extra indentation** exists before the backticks.
- Ensure **the backticks are on their own lines**.

---

 