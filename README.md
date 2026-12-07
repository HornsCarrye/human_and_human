# 🧬 Human Genetics: Mitochondrial Phylogeny & Nuclear Genome Analysis

## 📖 Overview
This repository contains a bioinformatics analysis of a human VCF file (Genotek genotyping data). The project includes reconstructing the human mitochondrial phylogeny, placing the individual on the evolutionary tree to determine their maternal haplogroup, and exploring the nuclear genome for functional variants, phenotypic traits, and clinical significance.

## 🛠️ Tools Used
*   **mafft** (Multiple sequence alignment)
*   **IQ-TREE 2** (Phylogenetic tree construction)
*   **bcftools / samtools** (VCF manipulation and consensus sequence generation)
*   **SnpEff** (Variant annotation and functional prediction)
*   **HaploGrep 3** (Mitochondrial haplogroup classification)
*   **iTOL** (Tree visualization)

---

## 🌳 1. Human Mitochondrial Phylogeny
A multiple sequence alignment of modern human mitochondrial genomes, the rCRS reference, and a Neanderthal outgroup was performed using MAFFT. A phylogenetic tree was constructed in IQ-TREE 2 (GTR+G model, 1000 bootstraps).
*   **Result:** The tree supports the **African origin** of modern humans. The deepest split among modern humans separates the ancient African lineage (L1c1d) from all other lineages. Non-African clades branch off from within the African L3 clade. Neanderthal stands as a distinct outgroup.

## 🧬 2. Placing the Sample on the Tree
*   **Data Processing:** The VCF file (GRCh37/hg19) contained 986 mitochondrial sites (971 reference, 15 alternative). *Note: Genotek aligned calls to the legacy UCSC hg19 chrM sequence (NC_001807.4), not the rCRS. Unmeasured chip positions were masked as 'N' during consensus generation.*
*   **HaploGrep Result:** The sample belongs to **Haplogroup H** with high confidence (Quality = green, Missing data = 0).
*   **Phylogenetic Placement:** On the combined tree, `My_sample` clusters within the **HV macroclade** (pink branch). This makes biological sense, as both H and V lineages share a common recent ancestor.

## 🧪 3. Nuclear Genome Exploration (SnpEff)
Variant annotation was performed using the GRCh37.75 database. 
*   **Variant Stats:** Out of 167,114 variants, SnpEff identified 5,031 missense variants, 3,071 synonymous variants, and several HIGH-impact structural disruptions.
*   **HIGH-impact variant example:** `CC2D2A` (stop_gained, HIGH). *Note: HIGH impact means structural protein disruption (e.g., early stop codon), but it does NOT automatically mean clinical disease, as it depends on the affected gene and zygosity.*

## 👀 4. Visible and Physiological Traits
Specific SNPs (rsIDs) were queried to predict phenotypic traits for the sample:

| Gene | rsID | Genotype | Predicted Phenotype | Confidence |
| :--- | :--- | :--- | :--- | :--- |
| **HERC2/OCA2** | rs12913832 | A/G (0/1) | Brown or intermediate (hazel/green) eyes | Moderate (Polygenic trait) |
| **MCM6/LCT** | rs4988235 | G/G (0/0) | Adult lactase non-persistence | High for European marker |
| **ACTN3** | rs1815739 | C/C (1/1) | Normal alpha-actinin-3 (577RR) | High (Biochemical) |
| **ABCC11** | rs17822931 | C/T (0/1) | Wet earwax | High |

*Note: Missing records in a genotyping array are not automatically reference calls.*

## 🏥 5. Clinical Variants
Variants were cross-referenced with ClinVar and CPIC guidelines:
1.  **DPYD (rs1801159, 0/1):** Marked as a drug response variant (expert-reviewed). Despite a moderate protein change (p.Ile543Val), CPIC guidelines treat it as normal, meaning no dose adjustment is needed for 5-FU.
2.  **CHI3L1 (rs880633, 1/1):** Listed for thalidomide response, but it is a very common variant (>50% of people) with weak clinical evidence and no CPIC guidelines.
*Key distinction:* A carrier has one recessive disease allele without being affected. A risk allele modifies probability. A diagnosis requires clinical-grade testing and phenotypic evaluation.

## 🩸 Bonus: Mitochondrial Medicine
*   **m.1555A>G:** Tested normal (reference allele A); no harmful mutation found (antibiotic-induced hearing loss risk is absent).
*   **m.3243A>G & m.11778G>A:** Not included on this genotyping chip.
*   *Heteroplasmy note:* Symptoms only appear if the mutated mtDNA copy fraction passes a certain threshold. Genotyping chips only give yes/no calls without read counts, so they cannot reliably measure heteroplasmy.

## 🚀 Reproducibility
To reproduce this analysis, ensure `mafft`, `iqtree2`, `bcftools`, and `snpEff` are installed. 
