# Molecular Docking of Org 43553 with Human LHCGR

## About this project
In my first project ([`lhcgr-mutation-analysis`](https://github.com/Oliul06/lhcgr-mutation-analysis)), I compared 10 Gain-of-Function (FMPP) and 10 Loss-of-Function (LHR) mutations in the human **LHCGR** receptor. Domain location separated the two groups (**p = 0.0214**, Chi-Square test): **Gain** mutations clustered in the transmembrane and cytoplasmic regions (8 TM, 2 Cyt, 0 EC), while **Loss** mutations were split between the extracellular and transmembrane domains (5 EC, 5 TM).

As a follow-up, I wanted to see whether any of those curated mutations sit inside or next to the receptor's drug-binding pocket. So I docked the small-molecule allosteric agonist **Org 43553 (`55Z`)** against the AlphaFold structure of LHCGR (`AF-P22888-F1`) using **CB-Dock3**.

## What I used
- **Protein:** Human LHCGR AlphaFold model (`AF-P22888-F1`, Chain A)
- **Ligand:** Org 43553 (PDB ligand `55Z`)
- **Docking tool:** CB-Dock3 (AutoDock Vina, CurPockets, and FitPocket)
- **Reference structure:** Cryo-EM structure of LHCGR bound to Org 43553 (PDB: `7FIH`)

## What I did and found

1. **Blind docking (`CurPockets`):**
   I let CB-Dock3 find cavities on its own, without telling it where the drug binds. The blind-docking cavities scored **`C4`: `-7.3`**, **`C3`: `-6.4`** and **`C5`: `-6.0` kcal/mol**. `C4` had 32 contact residues, and `C3` and `C5` had 27 each.

2. **Template-based docking (`FitPocket F1`, PDB `7FIH`):**
   I used the experimental cryo-EM complex (`7FIH`) as a template to map the known binding site onto the AlphaFold model. CB-Dock3 reported the top pocket as **`F1-C1`**, where the template pocket and a blind-search cavity coincide. It had **27 contact residues**. CB-Dock3 shows a Vina score of `0` for this pocket because the pose is copied from the experimental template, so it cannot be compared with the other scores.

3. **Targeted docking (re-scoring `F1`):**
   Since the template pocket has no real Vina score, I ran a targeted custom-cavity dock using 5 anchor residues from that pocket (`349:A,515:A,585:A,593:A,604:A`). This gave **`-5.9 kcal/mol`** with 26 contact residues.

## Summary

| Pocket | Method | Vina Score (kcal/mol) | Mutations among contact residues |
| :--- | :--- | :--- | :--- |
| **`F1-C1`** | Template-based (`FitPocket`, PDB `7FIH`) | `0` (template pose, not comparable) | **`A593P`** (Loss, transmembrane) |
| **`C4`** | Blind docking (`CurPocket`) | `-7.3` | **`M398T`**, **`M571I`** (both Gain, transmembrane) |
| **`C3`** | Blind docking (`CurPocket`) | `-6.4` | None found |
| **`C5`** | Blind docking (`CurPocket`) | `-6.0` | **`D564G`**, **`A568V`**, **`M571I`** (all Gain) |
| **`Custom`** | Targeted dock (`349:A,515:A,585:A,593:A,604:A`) | `-5.9` | Re-scored template pocket |

## Connection to the first project
Five of the 20 mutations I curated in Project #1 appear among the contact residues of docked pockets. **`A593P`** (Loss-of-Function, transmembrane) lies in the top-ranked pocket `F1-C1`, which matches the known Org 43553 site from `7FIH`. The blind-docking pockets `C4` and `C5` contain only Gain-of-Function mutations: **`M398T`** and **`M571I`** in `C4`, and **`D564G`**, **`A568V`** and **`M571I`** in `C5`.

This is a first look. Being near a docked ligand does not show that a mutation affects binding, and five overlaps out of 20 curated mutations are not proof of a link.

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
