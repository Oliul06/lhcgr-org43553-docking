# Molecular Docking of Org 43553 with Human LHCGR

## About this project
In my first project ([`lhcgr-mutation-analysis`](https://github.com/Oliul06/lhcgr-mutation-analysis)), I compared 10 Gain-of-Function (FMPP) and 10 Loss-of-Function (LHR) mutations in the human **LHCGR** receptor. Domain location separated the two groups (**p = 0.0214**, Chi-Square test): **Gain** mutations clustered in the transmembrane and cytoplasmic regions (8 TM, 2 Cyt, 0 EC), while **Loss** mutations were split between the extracellular and transmembrane domains (5 EC, 5 TM).

As a follow-up, I wanted to see whether any of those curated mutations sit inside or next to the receptor's drug-binding pocket. So I docked the small-molecule allosteric agonist **Org 43553 (`55Z`)** against the AlphaFold structure of LHCGR (`AF-P22888-F1`) using **CB-Dock3**.

## What I used
- **Protein:** Human LHCGR AlphaFold model (`AF-P22888-F1`, Chain A)
- **Ligand:** Org 43553 (`org43553.sdf`, PDB ligand `55Z`)
- **Docking tool:** CB-Dock3 (AutoDock Vina, CurPockets, and FitPocket)
- **Reference structure:** Cryo-EM structure of LHCGR bound to Org 43553 (PDB: `7FIH`)

## What I did and found

1. **Blind docking (`CurPockets`):**
   I let CB-Dock3 find cavities on its own, without telling it where the drug binds. The top pocket (**`C1`**) scored **`-8.2 kcal/mol`** (volume: **`2503 Å³`**) and overlapped with **`E354K`**, a Loss-of-Function mutation from Project #1 located in the extracellular domain. Because `C1` is very large, it is probably not the true Org 43553 binding site. Another blind-docking cavity (**`C4`**) scored **`-7.6 kcal/mol`** across 31 contact residues.

2. **Template-based docking (`FitPocket F1`, PDB `7FIH`):**
   I used the experimental cryo-EM complex (`7FIH`) as a template to map the known binding site onto the AlphaFold model. CB-Dock3 shows **`-0.0`** as the Vina score here. This is a placeholder, because it copies the experimental coordinates instead of running AutoDock Vina's scoring. The pocket had **27 contact residues**, and **`A593P`** (a transmembrane Loss-of-Function mutation from Project #1) lies inside it.

3. **Targeted docking (re-scoring `F1`):**
   Since `F1` gave `-0.0`, I ran a targeted custom-cavity dock using 5 anchor residues from that pocket (`349:A,515:A,585:A,593:A,604:A`) to get a real AutoDock Vina score. This gave **`-5.9 kcal/mol`** with 26 contact residues.

## Summary

| Pocket | Method | Vina Score (kcal/mol) | Mutation Overlap |
| :--- | :--- | :--- | :--- |
| **`C1`** | Blind docking (`CurPocket`) | `-8.2` | **`E354K`** (Loss-of-Function, extracellular) |
| **`C4`** | Blind docking (`CurPocket`) | `-7.6` | None |
| **`F1`** | Template-based (`FitPocket`, PDB `7FIH`) | `-0.0` *(placeholder)* | **`A593P`** (Loss-of-Function, transmembrane; 27 residues) |
| **`Custom`** | Targeted dock (`349:A,515:A,585:A,593:A,604:A`) | `-5.9` | Re-scored `F1` transmembrane pocket |

## Connection to the first project
Two Loss-of-Function mutations I had already curated in Project #1 fall inside docked pockets in this run. **`A593P`** (transmembrane) lies in the `7FIH` template pocket `F1`, the known Org 43553 binding region, so it is the more meaningful overlap. **`E354K`** (extracellular) lies in the large blind-docking pocket `C1`, which is probably not the true binding site.

This is a first look. Two overlaps out of 20 curated mutations suggest a possible link between mutation location and the ligand-binding region, but they are not proof.

## Limitations
- The 20 mutations were hand-picked, so the overlaps cannot show how common they are among patients.
- Docking was done on an AlphaFold predicted model, not on an experimentally solved structure of the receptor in its active state.
- Vina scores are approximate, and the blind-docking and targeted-docking scores are not directly comparable.
- The `F1` score is a placeholder and carries no binding-energy information.
- No experimental or free-energy validation was performed.



## Images

### Template-Based Docking (`FitPocket F1`, PDB `7FIH`)
![FitPocket F1 Template-Based Docking](f1_template_7fih.png)

### Blind Docking (`CurPocket C1`)
![CurPocket C1 Blind Docking](c1_blind_docking..png)
