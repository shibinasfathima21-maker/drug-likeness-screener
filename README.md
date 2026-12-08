# 💊 Drug-Likeness Screener

Screened 25 common drugs using **RDKit** and **Lipinski's Rule of Five** to predict oral bioavailability.

## 📊 Results

| Metric | Value |
| --- | --- |
| Total Drugs Tested | 25 |
| PASS ✅ | 23 |
| FAIL ❌ | 2 |

**Failed Drugs:**
- **Atorvastatin** - MW 558.6 (>500), LogP 6.31 (>5) - Too large & too lipophilic
- **Loratadine** - LogP 5.27 (>5) - Too lipophilic

## 🧪 How It Works

For each drug (SMILES), I calculated:
- **MW** - Molecular Weight
- **LogP** - Lipophilicity
- **HBD** - Hydrogen Bond Donors
- **HBA** - Hydrogen Bond Acceptors

**Lipinski's Rule:** A drug is likely orally active if:
- MW ≤ 500
- LogP ≤ 5
- HBD ≤ 5
- HBA ≤ 10

## 🛠️ Tools Used

- Python
- RDKit
- Pandas
- Matplotlib
- Google Colab

## 📈 Part 2: QSAR Analysis

Analyzed relationship between MW, TPSA and LogP.
- TPSA increases -> LogP decreases (Polar drugs are water-soluble)
- Atorvastatin is an outlier - high MW, high TPSA, still high LogP

## 📊 Graphs

### Lipinski Screening
![Lipinski](lipinski_graph.png)

### QSAR Analysis
![QSAR](qsar_graph.png)

## 📁 Files

- `drug_results.csv` - Full results for 25 drugs
- `graph.png` - MW vs LogP scatter plot (Green = PASS, Red = FAIL)

## 🚀 What I Learned

- How to convert SMILES to molecular descriptors using RDKit
- How to apply Lipinski's Rule for Virtual Screening
- How to visualize drug-likeness with Matplotlib

## 👤 Author

Shibinas - Aspiring Computational Chemist | Cheminformatics
