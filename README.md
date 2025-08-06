# Insulin
# insulin_variant_pipeline

This project generates variants of human insulin and evaluates them computationally using AI tools.

## 🔧 Dependencies

- Python 3.8+
- Conda or virtualenv
- ProteinMPNN
- TemStaPro
- AlphaFold2 (optional, structure upload supported)
- AutoDock Vina + MGLTools (local docking)

## 📁 Directory Structure

```bash
insulin_variant_pipeline/
├── data/
│   ├── 1znj.pdb  # Native insulin structure
│   ├── insulin_receptor.pdb  # Insulin receptor for docking
├── results/
├── generate_variants.py
├── run_temstapro.py
├── run_docking.py
├── utils.py
├── requirements.txt
├── colab_notebook.ipynb  # Fully guided Colab version
```

---

## ✅ 1. Variant Generation (ProteinMPNN)

```python
# generate_variants.py
import os
import subprocess

os.makedirs("results", exist_ok=True)
PDB = "data/1znj.pdb"
CMD = [
    "python", "ProteinMPNN/protein_mpnn_run.py",
    "--pdb_path", PDB,
    "--out_folder", "results",
    "--num_seq_per_target", "20",
    "--sampling_temp", "0.1"
]
subprocess.run(CMD)
```

---

## 🔥 2. Thermal Stability Prediction (TemStaPro)

```python
# run_temstapro.py
import subprocess

fasta_file = "results/variants.fasta"
output_file = "results/temstapro_scores.csv"

CMD = [
    "python", "TemStaPro/temstapro_predict.py",
    "--input", fasta_file,
    "--output", output_file,
    "--model", "TemStaPro/TEMpredictor_best.pt"
]
subprocess.run(CMD)
```

---

## 🔬 3. Docking with Insulin Receptor (AutoDock Vina)

```python
# run_docking.py
from utils import prepare_ligand, prepare_receptor, run_vina
import os

for i, variant_pdb in enumerate(os.listdir("results/variant_structures")):
    if not variant_pdb.endswith(".pdb"): continue
    ligand_path = f"results/variant_structures/{variant_pdb}"
    ligand_pdbqt = prepare_ligand(ligand_path)
    receptor_pdbqt = prepare_receptor("data/insulin_receptor.pdb")
    out_path = f"results/docking_scores/score_{i}.txt"
    run_vina(receptor_pdbqt, ligand_pdbqt, out_path)
```

---

## 🧰 Utility Functions

```python
# utils.py
import subprocess
import os

def prepare_ligand(pdb_path):
    pdbqt_path = pdb_path.replace(".pdb", ".pdbqt")
    subprocess.run(["prepare_ligand4.py", "-l", pdb_path, "-o", pdbqt_path])
    return pdbqt_path

def prepare_receptor(pdb_path):
    pdbqt_path = pdb_path.replace(".pdb", ".pdbqt")
    subprocess.run(["prepare_receptor4.py", "-r", pdb_path, "-o", pdbqt_path])
    return pdbqt_path

def run_vina(receptor_pdbqt, ligand_pdbqt, output_txt):
    subprocess.run([
        "vina",
        "--receptor", receptor_pdbqt,
        "--ligand", ligand_pdbqt,
        "--center_x", "20", "--center_y", "20", "--center_z", "20",
        "--size_x", "20", "--size_y", "20", "--size_z", "20",
        "--out", "results/out.pdbqt",
        "--log", output_txt
    ])
```

---

## 📓 Google Colab Notebook
**`colab_notebook.ipynb`** guides you through:

1. **Uploading insulin structure** or downloading [1ZNJ](https://www.rcsb.org/structure/1ZNJ)
2. **Downloading pretrained models** for ProteinMPNN and TemStaPro
3. **Running ProteinMPNN** on Colab (CPU or GPU)
4. **Thermal stability prediction** with TemStaPro
5. **Uploading AlphaFold2-predicted variants**
6. **Preparing ligand + receptor structures for docking (AutoDock Vina)**
7. **Visualizing variant structures and receptor binding using NGLViewer**
8. **Ranking variants by predicted thermostability + docking compatibility**

> 🧬 Note: Docking is visualized or prepared in Colab, but actual docking with AutoDock Vina must be done locally (due to binary constraints)

---

## 🧪 requirements.txt
```txt
biopython
numpy
pandas
torch
matplotlib
nglview
```
