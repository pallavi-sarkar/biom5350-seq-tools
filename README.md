# biom5350-seq-tools

Sequence utilities for BIOM5350: a Python script that reports base composition for every sequence in a FASTA file.

## Usage

```bash
python gc_content.py example.fasta
```

## Output

For each sequence, the script prints its length, GC content (%) and AT content (%), then a summary line with the mean GC content across all sequences. N and other ambiguous bases are ignored.

## Author

Pallavi Sarkar, BIOM5350 (2026)
