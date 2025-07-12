## Calling Variants

### Pileup-based callers (bcftools mpileup + call)

1. **Exit your InSilicoSeq virtual environment** (if you’re still in it):

```bash
deactivate
```
2. **Install bcftools and tabix** (needed to call and index VCFs):
    ```bash
    sudo apt update
    sudo apt install -y bcftools tabix
    ```