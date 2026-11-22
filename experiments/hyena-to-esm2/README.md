# Can HyenaDNA predict what ESM-2 sees in a protein?

HyenaDNA is a DNA model and ESM-2 is a protein model. This experiment checks whether HyenaDNA's
embedding of a gene's DNA can predict ESM-2's embedding of the protein that gene makes.

Both models stay frozen. A simple linear model (ridge regression) learns the mapping from
HyenaDNA's vector to ESM-2's vector on some genes, then is tested on genes it has never seen.
Related genes always stay on the same side of the split.

## What's in this folder
- `fetch_cds.py` - downloads GENCODE v46 and builds the gene/protein dataset
- `embed_hyena.py` - runs HyenaDNA on each gene
- `embed_esm2.py` - runs ESM-2 on each protein
- `fit_adapter.py` - the gene-level test, with baselines and controls
- `fit_codon_adapter.py` - the same test, one codon at a time
- `run_embed.sbatch`, `run_embed_esm2.sbatch` - Slurm jobs for the two embedding steps
- `inspect_embeddings.py` - a quick look at the saved embeddings
- `evidence/` - the logs and result files behind the report

## Before you start (PACE ICE)
- Use the `hyenadna_env` environment (torch 2.5.1, transformers 5.17.0), built with `setup_env.sh`
  from `registry/models/biology/hyenadna-small-32k`.
- Set your Slurm account and partition, then make a logs folder:
  ```
  export SBATCH_ACCOUNT=<your account>
  export SBATCH_PARTITION=<your gpu partition>
  mkdir -p logs
  ```
- Models are pinned so results repeat:
  - HyenaDNA `LongSafari/hyenadna-small-32k-seqlen-hf`, revision `8fe770c78eb13fe33bf81501612faeddf4d6f331`
  - ESM-2 `facebook/esm2_t6_8M_UR50D`, revision `c731040fcd8d73dceaa04b0a8e6329b345b0f5df`

## Run
Run these from this folder.

1. **Build the dataset.** Makes 500 genes by default (use `--max-genes 2000 --outdir data2000` for the larger run).
   ```
   python fetch_cds.py
   ```
2. **Embed the DNA.**
   ```
   FASTA=data/genes_cds.fasta sbatch run_embed.sbatch
   ```
3. **Embed the proteins.**
   ```
   FASTA=data/genes_protein.fasta sbatch run_embed_esm2.sbatch
   ```
   Wait for both jobs to finish (`squeue -u $USER`). Results appear in `outputs/run_<jobid>/`.
4. **Run the gene-level test.** Takes a couple of minutes.
   ```
   python fit_adapter.py --hyena outputs/run_<hyena job>/embeddings.pt --esm outputs/run_<esm job>/esm2_embeddings.pt
   ```
   For the 2000-gene data, also add:
   `--manifest data2000/genes_manifest.tsv --cds data2000/genes_cds.fasta --protein data2000/genes_protein.fasta`
5. **Run the per-codon test.** This needs the per-base and per-amino-acid vectors, so don't use
   `--no-per-base` or `--no-per-residue` in steps 2 and 3.
   ```
   python fit_codon_adapter.py --hyena <embeddings.pt> --esm <esm2_embeddings.pt>
   ```

Each test prints a results table and saves `.txt` and `.json` copies in `outputs/`.

## Built-in checks
The embedding scripts stop with an error if a check fails:
1. The model's output head reproduces its predictions from the saved vectors.
2. Running the same sequence twice gives the same vector.
3. Different sequences give different vectors. (On the 2000-gene data this fails once, because two
   genes have the exact same coding sequence. The test split keeps that pair together.)

Every test also runs controls that should score about zero: shuffled gene-protein pairs, and real
features paired with shuffled HyenaDNA vectors.

## Notes
- HyenaDNA reads left to right, so its state at base *i* has only seen bases 0 to *i*.
- Results and discussion are in the report. Logs and result files are in `evidence/`.