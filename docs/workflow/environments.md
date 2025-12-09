```markdown
# Managing Environments with Conda

Use conda environments to ensure reproducibility:

- Create environment files (YAML)
- Specify `conda:` in rules
- Example `envs/fastqc.yaml`:

```yaml
channels:
  - bioconda
  - conda-forge
  - defaults
dependencies:
  - bioconda::fastqc=0.11.9
   ```