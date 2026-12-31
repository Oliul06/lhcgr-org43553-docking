# Molecular Docking of Org 43553 with Human LHCGR

## About this project
In my first project ([`lhcgr-mutation-analysis`](https://github.com/Oliul06/lhcgr-mutation-analysis)), I compared 10 Gain-of-Function (FMPP) and 10 Loss-of-Function (LHR) mutations in the human **LHCGR** receptor. I found that domain location strongly separates the two groups (**p = 0.0214**, Chi-Square test)—**Gain** mutations cluster tightly in the transmembrane and cytoplasmic regions (8 TM, 2 Cyt, 0 EC), while **Loss** mutations are split between the extracellular and transmembrane domains (5 EC, 5 TM).

To follow up on that, I wanted to see whether any of those same disease mutations actually sit inside or right next to the receptor's drug-binding pocket. So I docked the small-molecule allosteric agonist **Org 43553 (`55Z`)** against the AlphaFold structure of LHCGR (`AF-P22888-F1`) using **CB-Dock3**.

## What I used
- **Protein:** Human LHCGR AlphaFold model (`AF-P22888-F1`, Chain A)
- **Ligand:** Org 43553 (`org43553.sdf`, PDB ligand `55Z`)
- **Docking tool:** CB-Dock3 (AutoDock Vina, CurPockets, and FitPocket)
- **Reference structure:** Cryo-EM structure of LHCGR bound to Org 43553 (PDB: `7FIH`)

## What I did & what I found
1. **Blind docking (`CurPockets`):**  
   First, I let CB-Dock3 find cavities on its own without telling it where the drug binds. The top pocket (**`C1`**) scored **`-8.2 kcal/mol`** (volume: **`2503 Å³`**) and directly overlapped with **`E354K`**, one of the Loss-of-Function mutations from Project #1. Another strong blind-docking cavity (**`C4`**) scored **`-7.6 kcal/mol`** across 31 contact residues.

2. **Template-based docking (`FitPocket F1`, PDB `7FIH`):**  
   Next, I used the experimental cryo-EM complex (`7FIH`) as a template to map the real physiological binding site onto the AlphaFold model. CB-Dock3 displays **`-0.0`** as the Vina score here—that's just a placeholder because it copies the experimental coordinates instead of running AutoDock Vina's scoring loop. That pocket had **27 contact residues**, and **`A593P`** (another Loss-of-Function mutation from Project #1) was right inside it.

3. **Targeted docking (re-scoring `F1`):**  
   Since `F1` gave `-0.0`, I ran a targeted custom-cavity dock using 5 anchor residues from that pocket (`349:A,515:A,585:A,593:A,604:A`) just to get a real AutoDock Vina score. That gave **`-5.9 kcal/mol`** with 26 contact residues.

### Quick Summary
| Pocket | Method | Vina Score (kcal/mol) | Mutation Overlap |
| :--- | :--- | :--- | :--- |
| **`C1`** | Blind docking (`CurPocket`) | `-8.2` | **`E354K`** (Loss-of-Function) |
| **`C4`** | Blind docking (`CurPocket`) | `-7.6` | — |
| **`F1`** | Template-based (`FitPocket`, PDB `7FIH`) | `-0.0` *(skipped/placeholder)* | **`A593P`** (Loss-of-Function; 27 residues) |
| **`Custom`** | Targeted dock (`349:A,515:A,585:A,593:A,604:A`) | `-5.9` | Re-scored `F1` transmembrane pocket |

## The overlap between both projects
What stood out to me most is how nicely the two projects line up: two Loss-of-Function mutations I had already curated in Project #1—**`E354K`** and **`A593P`**—showed up completely independently as direct ligand-contacting residues in this docking run (`C1` blind docking and the `7FIH` experimental template pocket `F1`). It ties the statistical domain split from the first project directly to real 3D drug-binding sites on the receptor.

## Images
### Template-Based Docking (`FitPocket F1`, PDB `7FIH`)
![FitPocket F1 Template-Based Docking](f1_template_7fih.png)

### Blind Docking (`CurPocket C1`)
![CurPocket C1 Blind Docking](c1_blind_docking..png)
