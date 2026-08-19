# **Shared Gene-Set TWAS Profiles and Tissue-Replicated Gene-Level Divergence Between Obsessive-Compulsive Disorder and Generalized Anxiety Liability**

Authors:

Ngo Cheung, MBBS(HK), FHKAM(Psychiatry)

Affiliations:

¹ Independent Researcher

Corresponding Author:

Ngo Cheung, MBBS, FHKAM(Psychiatry)

Hong Kong SAR, China

Tel: 98768323

Email: info@cheungngomedical.com

---

## **Abstract**

### **Background**

**Obsessive-compulsive disorder (OCD) and generalized anxiety symptoms overlap clinically and genetically, but shared polygenic liability does not establish that the same genetically regulated expression patterns operate within each phenotype. We compared cross-trait brain transcriptome-wide association study (TWAS) profiles at gene-set, biological-theme, and unique-gene levels.**

### **Methods**

**S-PrediXcan results were obtained from an OCD genome-wide association study comprising 53,660 cases and 2,044,417 controls and a quantitative generalized-anxiety symptom genome-wide association study of 693,869 individuals of European ancestry. Gene-level Z-scores were combined without tissue weighting across six GTEx brain regions. Forty-two curated gene sets were examined. Primary cross-trait analyses comprised Pearson profile correlation, paired Wilcoxon testing of matched gene Z-scores with false-discovery-rate correction across 42 sets, unique-gene sign classification, and replication of opposite signs across at least three shared tissues. Overlapping lists were additionally collapsed into 11 themes containing unique genes. Enrichment, permutation, bootstrap, and leave-one-out analyses were treated as secondary or sensitivity analyses.**

### **Results**

**The pipeline produced 22 tests passing its within-gene-set pooled FDR procedure, principally cross-trait profile or rank associations and repeated tests of the cellular-senescence set. This correction was performed separately within each gene-set run and was therefore not a global correction across all 42 sets. In the dedicated proximity analysis, five gene sets showed Pearson correlations with |r| \> 0.30 and BH-FDR \< 0.05 across the 42 Pearson tests: glucose-stimulated insulin secretion, complement, telomere biology, regulation of cellular senescence, and the HLA complex. No gene set survived the dedicated paired-Wilcoxon FDR analysis, and none of the 11 unique-gene themes survived theme-level FDR correction. Among 1,794 unique genes with Z-scores for both traits, 811 had opposite signs. Of these, 381 had |Z| ≥ 1.96 in at least one trait, 307 also showed opposite signs in at least half of three or more shared tissues, and 61 had |Z| ≥ 1.96 in both traits. Leading tissue-replicated opposite-sign genes included NBN, TNFRSF1A, GCDH, MBD3, SEMA3F, DECR1, FBXO7, PRKACA, HADH and MTOR. Thirty-three of 82 gene-set–trait summaries changed sign after sign-flip driver genes were removed, and 15 of 39 eligible gene sets changed sign after removal of the single most divergent gene.**

### **Conclusions**

**The strongest corrected evidence concerned similarity in the ordering of OCD and anxiety TWAS Z-scores within several gene sets rather than broad differences in their mean Z-scores. This shared profile structure coexisted with a substantial layer of tissue-replicated, opposite-sign genes. The results support partial statistical divergence at gene level but do not establish distinct pathway mechanisms, molecular subtypes, biomarkers, or treatment targets. Independent replication, colocalization, fine-mapping and analyses of measured expression are required.**

**Keywords:** **obsessive-compulsive disorder; anxiety; transcriptome-wide association study; S-PrediXcan; gene-set analysis; mitochondrial genes; cellular senescence; profile correlation**

---

# **Introduction**

## **Clinical and genetic overlap between OCD and anxiety**

**Obsessive-compulsive disorder and anxiety disorders frequently co-occur. Clinical samples of OCD show high rates of generalized anxiety disorder, panic disorder and social anxiety disorder, although estimates vary with recruitment setting and symptom dimension \[1,2\]. Obsessive-compulsive symptoms may also occur below the diagnostic threshold in people whose principal disorder is anxiety. In one clinical comparison, many patients with generalized anxiety disorder reported at least some obsessive or compulsive symptoms, although their structure and severity differed from those observed in OCD \[3\]. Threat anticipation, avoidance and repetitive negative thinking therefore cross conventional diagnostic boundaries, but these shared features do not imply complete diagnostic or biological equivalence \[4\].** ([pubmed.ncbi.nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/32134883/?utm_source=openai))

**Family and twin studies indicate that both OCD and anxiety are partly heritable \[5\]. The largest published OCD genome-wide association study identified substantial sharing of common-variant liability with anxiety and other psychiatric phenotypes \[6\]. The recent quantitative anxiety genome-wide association study similarly found broad genetic correlations with anxiety diagnoses, neuroticism and depression \[7\]. These observations are consistent with cross-disorder genomic analyses showing both shared and phenotype-specific components of psychiatric risk \[8\].**

## **Limits of categorical classification**

**The clinical heterogeneity within OCD and anxiety has encouraged dimensional and transdiagnostic approaches. Compulsivity, threat sensitivity, worry and repetitive negative thinking can be studied across diagnostic categories rather than being assigned exclusively to one disorder \[4,9\]. The Research Domain Criteria framework likewise emphasizes dimensions that can be examined across genes, cells, circuits, behaviour and self-report \[10,11\]. Such approaches may help clarify heterogeneity, but they do not by themselves validate a biological subtype or establish that a molecular association is clinically actionable.**

**Selective serotonin reuptake inhibitors are used in both OCD and anxiety disorders, but treatment protocols are not identical \[12,13\]. OCD commonly requires trials at higher target doses and for longer periods than those usually used for other anxiety disorders, subject to tolerability \[14\]. This clinical distinction is compatible with incomplete overlap between the disorders, although it is not evidence for any particular molecular mechanism.** ([psychiatry.vmcweb.org](https://psychiatry.vmcweb.org/psychiatry/sites/default/files/GRED%20pdfs/Stein%20et%20al_OCD_2019_Published.pdf))

## **TWAS as an approach to cross-trait comparison**

**Genome-wide association studies identify trait-associated loci, but most associated variants do not directly specify which genes or tissues mediate risk \[15\]. Transcriptome-wide association studies integrate expression quantitative trait locus weights with GWAS summary statistics to estimate the association between genetically predicted expression and a phenotype \[16,17\]. S-PrediXcan implements this approach using GWAS SNP effects and pre-trained tissue-specific expression models \[18\]. Because expression is predicted rather than measured in the GWAS participants, a TWAS Z-score represents an association with the genetically regulated component of expression and should not be interpreted as an observed change in transcription.**

**The present analysis focused on six GTEx brain tissues and 42 gene sets spanning mitochondrial and oxidative-phosphorylation genes, NAD-related genes, cellular senescence and telomere biology, apoptosis, insulin and GLP-1 signalling, synaptic plasticity and pruning, complement, monoamines, and adult glial markers \[19\]. These themes were selected because energy regulation, stress adaptation, cellular maintenance, glial function and circuit refinement have previously been discussed in relation to psychiatric illness \[20–27\]. Their inclusion provided a structured hypothesis space, but membership in a curated list was not treated as evidence that the corresponding pathway was active in a particular disorder.**

## **Study aims**

**The primary aim was to determine whether OCD and quantitative generalized-anxiety liability showed similar or different gene-level TWAS profiles within the selected gene sets. Three questions were pre-specified for interpretation:**

1. **Do matched gene Z-scores within a set show cross-trait profile similarity?**  
2. **Do matched gene Z-scores differ systematically between OCD and anxiety after correction across the 42 sets?**  
3. **Which unique genes have opposite TWAS signs, and are those signs reproduced across the shared brain tissues?**

**Secondary aims were to evaluate unique-gene themes, nominal within-trait enrichment, overlap between gene lists, and sensitivity of set-level Stouffer statistics to influential genes. Directional claims about senescence, astrocyte, apoptosis, pruning or metabolic mechanisms were not treated as established a priori.**

---

# **Methods**

## **GWAS summary statistics**

**OCD summary statistics were obtained from the European-ancestry meta-analysis reported by Strom et al., comprising 53,660 cases and 2,044,417 controls from 28 cohorts \[6\]. Anxiety summary statistics came from the genome-wide meta-analysis by Skelton et al., which analysed quantitative generalized-anxiety symptom severity in 693,869 individuals of European ancestry from 14 cohorts \[7\]. The anxiety phenotype was dimensional and should not be equated with a case-control diagnosis of generalized anxiety disorder.** ([nature.com](https://www.nature.com/articles/s41588-025-02189-z.pdf))

**The two GWAS therefore differed in phenotype definition, sample size and design. OCD Z-scores reflected association with case status, whereas anxiety Z-scores reflected association with greater symptom severity. Throughout this article, positive Z is interpreted as higher genetically predicted expression being associated with OCD case liability or greater anxiety symptom severity, assuming that the retained GWAS files were coded in those directions.**

## **S-PrediXcan data and tissue models**

**The retained analysis contained S-PrediXcan output for six shared brain tissues: anterior cingulate cortex BA24, amygdala, caudate basal ganglia, frontal cortex BA9, hippocampus, and nucleus accumbens basal ganglia. The tissue labels corresponded to GTEx brain models \[18,19\]. The GWAS participants did not have measured brain expression; tissue-specific expression associations were imputed using pre-trained expression weights and GWAS SNP effects.** ([pubmed.ncbi.nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/32913098/?utm_source=openai))

**The downstream pipeline read gene symbols and tissue-specific S-PrediXcan Z-scores from the retained result files. Duplicate gene rows within a tissue file were reduced to the first occurrence. For each gene and trait, the six available tissue Z-scores were combined by an unweighted Stouffer statistic: the sum of the available tissue Z-scores divided by the square root of the number of contributing tissues. No additional sample-size weighting was used in this cross-tissue step.**

**The retained code and output summaries did not record an additional prediction-performance R² filter or identify the covariance/LD reference used during the upstream S-PrediXcan execution. These details could not be reconstructed from the downstream files and are therefore not asserted. No additional prediction-R² filter was applied by the downstream pipeline. No PsychENCODE-specific output was identified among the six retained tissue files.**

## **Gene-set selection**

**Forty-two gene sets were compiled from Gene Ontology, Reactome, KEGG, WikiPathways, MSigDB Hallmark collections, published mitochondrial signatures and adult glial marker lists \[28–33\]. The analysed families were:**

* **NAD metabolism, NAD binding and sirtuin-related sets;**  
* **mitochondrial, oxidative-phosphorylation and PGC-related sets;**  
* **cellular senescence, regulation of senescence and telomere sets;**  
* **intrinsic apoptosis and BCL2-family sets;**  
* **insulin secretion and GLP-1-related sets;**  
* **synaptic plasticity, long-term potentiation, glutamatergic and synapse-pruning sets;**  
* **complement and HLA sets;**  
* **adult astrocyte, oligodendrocyte and microglial marker sets;**  
* **AMPK/mTOR, monoamine and related contextual sets.**

**Genes were harmonized to uppercase symbols. Ensembl identifiers were mapped to gene symbols when a mapping was available in the S-PrediXcan files. A gene set was retained when at least one listed gene was present, although tests with fewer than six matched genes were treated as unreliable or descriptive.**

## **Gene-set overlap and theme collapse**

**Gene-set overlap was quantified with the Jaccard index using genes observed in the TWAS data. Four pairs had Jaccard overlap above 0.40: Reactome Cellular Senescence and Reactome Senescence, J \= 1.000; Reactome GLP-1 Regulation of Insulin Secretion and Reactome Regulation of Insulin Secretion, J \= 0.538; GOBP Cellular Senescence and GOBP Regulation of Cellular Senescence, J \= 0.505; and WikiPathways NAD Biosynthetic Pathways and WikiPathways NAD Metabolism, J \= 0.407. Related lists were consequently treated as overlapping representations rather than independent replications.**

**For theme-level analysis, genes were collapsed to one row per unique symbol within 11 themes: senescence, NAD, apoptosis, mitochondria, complement/pruning, insulin/GLP-1, AMPK/mTOR, telomere, synaptic plasticity, monoamines and glia. A gene appearing in several lists within the same theme was counted once.**

## **Statistical hierarchy**

### **Box 1\. Statistical quantities used in the analysis**

| Quantity | Definition |
| ----- | ----- |
| **Tissue-specific gene Z** | **The S-PrediXcan association between genetically predicted expression in one tissue and the phenotype.** |
| **Gene meta-Z** | **The unweighted Stouffer combination of the available tissue-specific Z-scores for one gene and one phenotype.** |
| **Gene-set mean Z** | **The arithmetic mean of gene meta-Z values within a list.** |
| **Gene-set Stouffer Z** | **The sum of gene meta-Z values divided by the square root of the number of genes. This is an aggregate statistic across genes, not a tissue Z-score.** |
| **Profile correlation** | **Pearson or Spearman correlation between the OCD and anxiety gene meta-Z vectors for the same matched genes.** |
| **Mean difference** | **Mean gene meta-Z for OCD minus mean gene meta-Z for anxiety.** |
| **Opposite-sign gene** | **A gene for which the OCD and anxiety meta-Z values had different signs.** |
| **Same-sign magnitude gene** | \*\*A gene with concordant signs, |

## **Primary cross-trait tests**

**At gene-set level, the paired Wilcoxon signed-rank test was the primary test of whether matched gene Z-scores differed between OCD and anxiety. BH-FDR was calculated across the 42 paired-Wilcoxon p-values \[34\]. Paired Cohen’s d was reported as an effect-size description. Mann–Whitney U and Welch tests treated the two Z-score distributions as unpaired and were retained only as sensitivity analyses.**

**For profile proximity, Pearson correlation was primary, with Spearman correlation, Kendall tau, Lin’s concordance correlation coefficient and cosine similarity as secondary measures \[35\]. BH-FDR was calculated across the 42 Pearson p-values in the downstream analysis. Correlations with |r| \> 0.30 were highlighted to avoid treating very small correlations as substantial merely because a large gene set yielded a low p-value.**

**The pipeline also generated files labelled “family-wise FDR” by pooling the p-values produced within each single-gene-set run. Because these corrections were performed independently for each gene set, they did not constitute a single correction across all 42 gene sets and did not control the family-wise error rate in its conventional sense. They are described here as within-gene-set pooled FDR results.**

## **Within-trait enrichment**

**For each gene set and trait, gene-level meta-Z values were aggregated with a Stouffer statistic. In robust mode, values were winsorized at the first and 99th percentiles before parametric summaries were calculated. Competitive permutation p-values were obtained from 10,000 random sets of genes of the same size drawn without replacement from all genes with available Z-scores. Bootstrap percentile confidence intervals used 2,000 resamples.**

**Permutation p-values were corrected across the full set of gene-set–trait enrichment rows. Enrichment was not classified as high confidence solely because |Stouffer Z| exceeded a fixed value. Nominal permutation findings that did not survive the enrichment FDR were treated as exploratory.**

## **Unique-gene divergence**

**Gene rows were collapsed to one row per unique symbol, preventing genes such as NBN from being counted repeatedly because they appeared in several lists. Genes were classified as opposite-sign, concordant, same-sign magnitude, or zero/missing. The primary gene-level list required:**

1. **opposite OCD and anxiety signs;**  
2. **|Z| ≥ 1.96 in at least one trait; and**  
3. **opposite signs in at least 50% of a minimum of three shared tissues.**

**This procedure was descriptive and did not assign a gene-level multiple-testing p-value. A stricter secondary list required |Z| ≥ 1.96 in both traits. Recurrence was counted across independent themes, not across overlapping gene lists. Genes in the HLA set were treated as representatives of one correlated MHC locus rather than as independent signals.**

## **Residual divergence and robustness**

**For gene sets containing at least ten matched genes, OCD Z was regressed on anxiety Z. The median absolute residual across eligible sets was used to describe genes lying far from the shared cross-trait profile.**

**Leave-one-out influence analysis recalculated the set Stouffer statistic after removing each gene. A gene–set–trait entry was flagged when removal changed the Stouffer magnitude by more than 20% or reversed its sign. Two robustness summaries were used: removal of all genes individually identified as sign-flip drivers, and removal of the single opposite-sign gene with the largest absolute cross-trait difference in each eligible set.**

**All analyses used Python, pandas, NumPy and SciPy. The master random seed was 42\.**

---

# **Results**

## **Overview of analysed genes and gene sets**

**The analysis included 42 gene sets and 3,917 gene-set membership rows. After collapse to one row per symbol, 1,794 unique genes had meta-Z values for both OCD and anxiety. Six shared tissues were available for tissue-level sign evaluation.**

**Across the 42 gene sets, 22 of the pipeline’s test-level results met its within-gene-set pooled FDR threshold. Thirteen were profile, rank-correlation or concordance tests, and nine were repeated differential or permutation tests for GOBP Cellular Senescence. Because the adjustment was performed separately within each gene-set run, these 22 entries were not interpreted as 22 independent study-wide discoveries.**

## **Cross-trait profile proximity**

**Eight gene sets met the descriptive criterion of Pearson p \< 0.05 and |r| \> 0.30. Five remained significant after BH correction across the 42 Pearson tests: glucose-stimulated insulin secretion, complement, telomere biology, regulation of cellular senescence, and the HLA complex (Table 1). These positive correlations indicate that genes tended to retain a similar relative ordering between the OCD and anxiety Z profiles within those lists. They do not imply equal Z-score magnitude or identical biological effects.**

**Several additional profile or rank tests appeared in the pipeline’s within-gene-set pooled FDR files, including Mootha Mitochondria, Mootha PGC, Hallmark Oxidative Phosphorylation and regulation of synaptic plasticity. Those p-values were low, but their effect sizes were not included among the moderate-correlation results in the downstream proximity summary. The four-gene WikiPathways GLP-1 set showed Spearman ρ \= 1.00, but its very small sample size precluded a stable general conclusion.**

### **Table 1\. Primary corrected cross-trait statistical results**

| Analysis level | Gene set or theme | Effect estimate | Raw p | FDR | Correction scope |
| ----- | ----- | ----- | ----- | ----- | ----- |
| **Profile** | **GOBP Insulin Secretion Involved in Cellular Response to Glucose Stimulus** | **Pearson r \= 0.508; n \= 51** | **0.000141** | **0.001974** | **42 Pearson tests** |
| **Profile** | **Reactome Complement** | **Pearson r \= 0.575; n \= 33** | **0.000471** | **0.003744** | **42 Pearson tests** |
| **Profile** | **Reactome Telomere** | **Pearson r \= 0.449; n \= 55** | **0.000577** | **0.003744** | **42 Pearson tests** |
| **Profile** | **GOBP Regulation of Cellular Senescence** | **Pearson r \= 0.551; n \= 34** | **0.000733** | **0.003848** | **42 Pearson tests** |
| **Profile** | **HLA Complex** | **Pearson r \= 0.661; n \= 17** | **0.003866** | **0.01804** | **42 Pearson tests** |
| **Gene-set difference** | **GOBP Cellular Senescence** | **Mean Δ \= −1.013; paired d \= −0.33** | **0.005566** | **0.2226** | **42 paired-Wilcoxon tests** |
| **Theme difference** | **Senescence** | **Mean Δ \= −0.162; n \= 241** | **0.2316** | **0.6368** | **11 theme tests** |

**Note.** **Mean Δ \= mean OCD gene meta-Z minus mean anxiety gene meta-Z. The profile FDR values were calculated across the 42 Pearson tests. The GOBP Cellular Senescence paired test was nominally significant but did not survive the dedicated correction across 42 gene sets.**

## **Paired gene-set and theme comparisons**

**No gene set survived BH-FDR \< 0.05 in the dedicated paired-Wilcoxon analysis across 42 sets. Five sets had nominal paired-Wilcoxon p-values below 0.05: GOBP Cellular Senescence, p \= 0.005566, FDR \= 0.2226, paired d \= −0.33; KEGG Nicotinate and Nicotinamide Metabolism, p \= 0.01409, FDR \= 0.2819, paired d \= −0.61; Adult Astrocyte Markers, p \= 0.03874, FDR \= 0.3369, paired d \= 0.37; GOBP Regulation of Cellular Senescence, p \= 0.04838, FDR \= 0.3369, paired d \= −0.32; and Reactome Intrinsic Pathway for Apoptosis, p \= 0.04861, FDR \= 0.3369, paired d \= 0.27. These comparisons were classified as exploratory.**

**The theme-level unique-gene analysis likewise yielded no corrected difference. All paired-Wilcoxon FDR values were at least 0.6368 (Table 2). The lowest raw p-value was observed for the insulin/GLP-1 theme, p \= 0.1735, followed by mitochondria, telomere and senescence, all with p \> 0.22.**

### **Table 2\. Theme-collapsed analysis using unique genes**

| Theme | Unique genes | Sets represented | Stouffer OCD | Stouffer anxiety | Mean Δ | Paired-Wilcoxon p | FDR | Pearson r | Opposite-sign genes |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| **Insulin/GLP-1** | **118** | **5** | **3.88** | **−0.51** | **0.404** | **0.1735** | **0.6368** | **0.38** | **50** |
| **Mitochondria** | **633** | **3** | **2.56** | **0.64** | **0.076** | **0.2289** | **0.6368** | **0.23** | **302** |
| **Telomere** | **55** | **1** | **−3.38** | **1.20** | **−0.617** | **0.2303** | **0.6368** | **0.45** | **24** |
| **Senescence** | **241** | **5** | **−1.65** | **0.86** | **−0.162** | **0.2316** | **0.6368** | **0.08** | **111** |
| **Synaptic plasticity** | **240** | **3** | **1.38** | **−1.08** | **0.159** | **0.3494** | **0.7634** | **0.24** | **113** |
| **Apoptosis** | **422** | **5** | **2.14** | **0.76** | **0.067** | **0.4164** | **0.7634** | **0.16** | **183** |
| **Glia** | **77** | **3** | **−0.67** | **−1.41** | **0.085** | **0.5378** | **0.7691** | **0.21** | **33** |
| **Complement/pruning** | **63** | **3** | **1.62** | **0.21** | **0.178** | **0.5630** | **0.7691** | **0.51** | **25** |
| **Monoamines** | **69** | **1** | **1.82** | **−0.33** | **0.259** | **0.6293** | **0.7691** | **0.07** | **31** |
| **NAD** | **65** | **7** | **0.18** | **−0.72** | **0.113** | **0.7381** | **0.8119** | **0.07** | **25** |
| **AMPK/mTOR** | **113** | **3** | **−2.21** | **−2.07** | **−0.013** | **0.9745** | **0.9745** | **−0.04** | **57** |

**Note.** **Genes were counted once within each theme. None of the 11 paired tests survived FDR correction. Stouffer statistics are descriptive theme summaries and should not be interpreted as evidence of pathway activation.**

## **Exploratory within-trait enrichment**

**The signs of the two trait-specific gene-set Stouffer statistics agreed in 22 of 42 sets, giving an overall sign-concordance rate of 0.524. Several large descriptive contrasts were observed: GOBP Cellular Senescence was positive in anxiety and negative in OCD, 4.31 versus −4.25; GOMF NAD-Plus Binding was negative in anxiety and positive in OCD, −4.90 versus 2.27; Adult Astrocyte Markers were negative in anxiety and near zero in OCD, −5.66 versus 0.68; and GOBP Synapse Pruning was negative in OCD and near zero in anxiety, −4.82 versus 0.16. Reactome Intrinsic Apoptosis was positive in both traits but larger in OCD, 5.62 versus 0.66, while Reactome Complement was also positive in both, 5.01 versus 1.44.**

**Seven gene-set–trait rows had nominal permutation p \< 0.05 (Table 3). None survived enrichment FDR correction, for which adjusted values ranged from 0.3927 to 0.5076. The corresponding directions are therefore reported as exploratory aggregate patterns rather than primary pathway findings.**

### **Table 3\. Exploratory gene-set enrichment rows with nominal permutation p \< 0.05**

| **Gene set** | **Trait** | **Genes** | **Coverage** | **Stouffer Z** | **Mean |Z|** | **Permutation p** | **Enrichment FDR** | **Sign stable after driver removal** |  
 |---|---|---:|---:|---:|---:|---:|---:|---|  
 | **Reactome Intrinsic Pathway for Apoptosis** | **OCD** | **47** | **86%** | **5.62** | **1.87** | **0.005999** | **0.3927** | **Yes** |  
 | **Reactome Complement** | **OCD** | **33** | **29%** | **5.01** | **1.48** | **0.0144** | **0.3927** | **Yes** |  
 | **GOBP Synapse Pruning** | **OCD** | **17** | **94%** | **−4.82** | **1.73** | **0.0164** | **0.3927** | **Yes** |  
 | **Adult Astrocyte Markers** | **Anxiety** | **34** | **85%** | **−5.66** | **1.86** | **0.0187** | **0.3927** | **Yes** |  
 | **GOBP Cellular Senescence** | **OCD** | **75** | **69%** | **−4.25** | **1.68** | **0.0348** | **0.5076** | **Yes** |  
 | **GOMF NAD-Plus Binding** | **Anxiety** | **17** | **90%** | **−4.90** | **1.90** | **0.0416** | **0.5076** | **Yes** |  
 | **KEGG Nicotinate and Nicotinamide Metabolism** | **Anxiety** | **22** | **92%** | **4.84** | **1.95** | **0.0423** | **0.5076** | **Yes** |

**Note.** **The FDR was calculated across the full enrichment table before nominally significant rows were selected. “Sign stable” means that the Stouffer direction did not reverse after removal of genes identified as sign-flip drivers in the leave-one-out analysis. Stability of the sign does not imply that the enrichment was significant after FDR correction.**

## **Unique-gene sign divergence**

**Among the 1,794 unique genes, 811 had opposite OCD and anxiety signs, 719 were directionally concordant, 232 had concordant signs but a cross-trait magnitude difference of at least 2.0, and 32 were zero or otherwise unclassified. Of the 811 opposite-sign genes, 381 had |Z| ≥ 1.96 in at least one trait, and 61 met this threshold in both traits.**

**A total of 307 opposite-sign, |Z|-gated genes reproduced the opposite direction in at least half of three or more shared tissues. Table 4 presents leading examples for which both trait-level meta-Z values also exceeded |1.96|. The largest absolute differences included NBN, TNFRSF1A, MBD3, SEMA3F, DECR1, FBXO7, GCDH and GLS2.**

### **Table 4\. Leading tissue-replicated opposite-sign genes with |Z| ≥ 1.96 in both traits**

| Gene | Z OCD | Z anxiety | ΔZ: OCD − anxiety | Fraction of tissues opposite | Themes represented |
| ----- | ----- | ----- | ----- | ----- | ----- |
| **NBN** | **−3.49** | **7.76** | **−11.25** | **1.00** | **3** |
| **MBD3** | **−3.46** | **7.28** | **−10.74** | **1.00** | **1** |
| **SEMA3F** | **2.91** | **−7.73** | **10.64** | **1.00** | **1** |
| **TNFRSF1A** | **3.72** | **−6.79** | **10.52** | **1.00** | **3** |
| **DECR1** | **3.52** | **−6.60** | **10.12** | **1.00** | **1** |
| **FBXO7** | **6.52** | **−3.22** | **9.74** | **1.00** | **1** |
| **GLS2** | **−7.33** | **2.36** | **−9.69** | **0.83** | **1** |
| **GCDH** | **4.18** | **−5.25** | **9.43** | **1.00** | **1** |
| **CHRNE** | **−3.94** | **5.47** | **−9.41** | **1.00** | **1** |
| **TIMM44** | **−3.65** | **5.11** | **−8.76** | **1.00** | **1** |
| **HPGD** | **5.10** | **−3.36** | **8.46** | **1.00** | **1** |
| **PRKACA** | **3.55** | **−3.86** | **7.42** | **1.00** | **3** |
| **MTOR** | **−2.81** | **4.38** | **−7.20** | **1.00** | **2** |
| **SLC1A3** | **−3.43** | **3.49** | **−6.92** | **1.00** | **1** |
| **HADH** | **−3.45** | **3.14** | **−6.59** | **1.00** | **2** |
| **CDKN2A** | **−2.83** | **3.39** | **−6.22** | **0.83** | **2** |

**Note.** **The tissue fraction is the proportion of paired tissue Z-scores with opposite OCD and anxiety signs. Theme recurrence was calculated after collapsing overlapping lists. These associations do not demonstrate that expression of the listed gene causally changes either phenotype.**

**Sixty-two opposite-sign, |Z|-gated genes occurred in at least two themes. The highest-ranking included NBN, TNFRSF1A and PRKACA across three themes; HADH, MTOR, CDKN2A and CEBPB across two themes; TREM2 across three themes; and MAPK8 across four themes. Because the themes themselves share biological annotations and the same TWAS association can enter more than one theme, recurrence was treated as prioritization rather than independent replication.**

**Only one of the 307 primary genes, HLA-DOB, belonged to the HLA-complex list. The other 306 were outside that list. All HLA findings were nevertheless treated as one MHC locus because of extensive linkage disequilibrium.**

## **Same-sign magnitude differences**

**Thirty-seven genes had |Z| ≥ 1.96 in both traits, the same direction of association, and |ΔZ| ≥ 2.0. These genes were not classified as discordant. Leading examples are shown in Table 5\. MTCH2, HLA-DMA, GLYCTK, CAT, OLR1 and CD40 had substantial magnitude differences despite retaining the same sign.**

### **Table 5\. Leading same-sign magnitude differences**

| Gene | Z OCD | Z anxiety | ΔZ: OCD − anxiety | Direction |
| ----- | ----- | ----- | ----- | ----- |
| **MTCH2** | **−6.33** | **−12.76** | **6.43** | **Negative in both** |
| **HLA-DMA** | **−3.51** | **−8.84** | **5.33** | **Negative in both** |
| **GLYCTK** | **3.48** | **8.73** | **−5.25** | **Positive in both** |
| **CAT** | **7.72** | **2.72** | **5.00** | **Positive in both** |
| **OLR1** | **−2.50** | **−7.39** | **4.89** | **Negative in both** |
| **GFM1** | **−2.23** | **−6.62** | **4.39** | **Negative in both** |
| **PPOX** | **4.80** | **9.13** | **−4.33** | **Positive in both** |
| **ABHD5** | **−2.02** | **−6.32** | **4.31** | **Negative in both** |
| **CD40** | **−9.47** | **−13.69** | **4.22** | **Negative in both** |
| **AMT** | **−3.35** | **−7.51** | **4.17** | **Negative in both** |
| **BAG6** | **7.74** | **3.63** | **4.10** | **Positive in both** |
| **PAX6** | **4.72** | **8.68** | **−3.97** | **Positive in both** |
| **PDP1** | **4.84** | **8.55** | **−3.71** | **Positive in both** |
| **YPEL3** | **−8.46** | **−4.85** | **−3.62** | **Negative in both** |
| **KLB** | **1.97** | **5.48** | **−3.51** | **Positive in both** |

**Note.** **These genes agree in direction and differ only in estimated association magnitude. They should not be combined with the opposite-sign genes in Table 4\.**

## **Influence and leave-out analyses**

**The leave-one-out analysis identified 1,670 influential gene–set–trait entries. Of 82 evaluable gene-set–trait summaries, 33 reversed their Stouffer sign after genes individually identified as sign-flip drivers were removed. Sign-unstable results included the OCD GOBP Regulation of Cellular Senescence set, the anxiety Reactome Complement and Telomere sets, both CAMKK–AMPK summaries, the anxiety Reactome Intrinsic Apoptosis summary, several NAD-related summaries and both small WikiPathways GLP-1 summaries.**

**A second analysis removed the single opposite-sign gene with the largest cross-trait difference in each eligible set. Fifteen of 39 sets reversed at least one trait-specific Stouffer sign. The dropped genes included SIRT3, PARP4, PAWR, LAMTOR3, TREM2, PRKACA, BCL2L1, NBN, SEMA3F, GNB2 and RAB3GAP1. These reversals indicated that a considerable proportion of set-level directional contrasts were representations of individual gene divergence rather than stable shifts in the full gene set.**

**Tissue sign consistency between individual tissue Z-scores and gene-level meta-Z values was at least 0.60 for every evaluable gene-set–trait row. This indicated that the gene meta-Z signs were not generally produced by only one tissue, although the shared GWAS and correlated tissue prediction models mean that the six tissues cannot be considered independent replications.**

## **CD40 sensitivity**

**CD40 was included because it is a member of the Mootha Mitochondria list, not because it is a canonical oxidative-phosphorylation gene. For OCD, the Mootha Mitochondria Stouffer statistic changed from 2.113 to 2.619 after CD40 was removed. For anxiety, it changed from −1.770 to −1.045. CD40 therefore affected the magnitude but did not determine the sign of either summary. It was not treated as a mitochondrial mechanism or included among the opposite-sign genes because its Z-score was negative in both traits.**

## **Summary of the results**

**The corrected analyses showed significant cross-trait profile similarity within several gene sets, but no gene set or biological theme survived the dedicated FDR-corrected paired comparison. Exploratory enrichment directions were heterogeneous and did not survive enrichment FDR. At gene level, opposite TWAS signs were common: 307 |Z|-gated genes showed tissue-replicated opposite directions, including 61 with |Z| ≥ 1.96 in both traits. The largest opposite, tissue-replicated TWAS Z differences included NBN, TNFRSF1A, GCDH, MBD3, SEMA3F, DECR1 and FBXO7. After removal of a single leading opposite-sign gene, 15 gene-set Stouffer summaries changed sign.**

---

# **Discussion**

## **Principal findings**

**The principal finding was not a simple division of OCD and anxiety into separate pathway axes. Instead, two statistical features coexisted. First, gene Z-scores showed significant positive cross-trait correlations within several lists, indicating shared profile structure. Second, a large subset of individual genes had opposite OCD and anxiety TWAS signs, and many of those signs were reproduced across the six shared tissues.**

**The corrected profile associations were observed in gene sets related to glucose-stimulated insulin secretion, complement, telomere biology, regulation of cellular senescence and the HLA complex. These correlations concern the relative ordering of genes. A positive correlation can coexist with a difference in mean Z, with individual opposite-sign genes, or with a small number of large residuals. It should therefore be described as shared profile proximity rather than shared pathway activation.**

**The null dedicated pairwise analysis is equally important. None of the 42 paired-Wilcoxon tests survived FDR correction, and none of the 11 themes survived its unique-gene paired correction. GOBP Cellular Senescence generated repeated low p-values in the pipeline’s within-gene-set pooled analysis, but its dedicated paired-Wilcoxon FDR was 0.2226 and the collapsed senescence theme had FDR \= 0.6368. Accordingly, the data do not support a primary claim that anxiety is globally characterized by stronger senescence expression than OCD.**

## **Interpretation of the gene-level findings**

**The unique-gene collapse distinguished directionally opposite associations from simple differences in magnitude. This distinction materially changed the gene-level interpretation. MTCH2, CD40 and NMNAT2 were prominent in earlier rankings of |ΔZ|, but their signs agreed between traits. They therefore indicate stronger or weaker association magnitude within a shared direction, not divergence. By contrast, the genes in Table 4 showed genuinely opposite signs.**

**NBN had one of the largest opposite differences. NBN encodes nibrin, a component of the MRE11–RAD50–NBN complex involved in detecting and responding to DNA double-strand breaks \[36\]. Its negative OCD and positive anxiety TWAS signs are therefore compatible with, but do not demonstrate, a difference in genetically associated DNA-damage-response regulation. A TWAS association cannot determine whether NBN is causal, whether the same variant drives the expression and phenotype associations, or whether predicted expression corresponds to pathway activity.** ([pubmed.ncbi.nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/31537806/?utm_source=openai))

**SIRT3 showed positive OCD and negative anxiety Z-scores, although it did not meet the stricter both-significant criterion. SIRT3 is a mitochondrial NAD-dependent deacetylase involved in the regulation of mitochondrial metabolism and oxidative-stress responses \[37\]. Its opposite TWAS sign is compatible with different genetic associations involving SIRT3-regulated expression, but it is not evidence of deficient mitochondrial buffering in anxiety or enhanced SIRT3 activity in OCD.** ([pmc.ncbi.nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3764467/?utm_source=openai))

**TNFRSF1A encodes TNF receptor 1, which can connect TNF signalling with inflammatory, survival and cell-death pathways \[38\]. The opposite TNFRSF1A signs may prioritize this locus for follow-up but cannot distinguish among those downstream processes. CDKN2A encodes p16INK4a and ARF products involved in cell-cycle control and is frequently used as part of a multi-marker assessment of cellular senescence \[24\]. Its opposite TWAS signs are compatible with differential genetically regulated expression but do not show that senescent cells are more abundant in either phenotype.** ([pubmed.ncbi.nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/12040173/?utm_source=openai))

**CLTCL1, which was a one-trait extreme rather than a both-significant primary gene, encodes CHC22 clathrin. Experimental work has linked CHC22 to intracellular membrane traffic and formation of insulin-responsive GLUT4 storage compartments in human muscle and adipose tissue \[39\]. The relevance of that function to the brain tissues analysed here is uncertain. CLTCL1 should consequently not be described as evidence of reduced astrocyte support or altered glial endocytosis without direct cell-specific expression data.** ([pubmed.ncbi.nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/31159924/?utm_source=openai))

**MTOR coordinates cellular growth and metabolism with nutrient, energy and growth-factor signals \[40\]. Its negative OCD and positive anxiety TWAS signs may justify locus-level follow-up, but they do not establish reduced mTOR activity in OCD or increased activity in anxiety. TREM2 is a microglial receptor with experimental evidence for roles in phagocytosis and synapse elimination, including developmental studies in mice \[41\]. The TREM2 sign difference is therefore compatible with differential microglial genetic association, but it is not direct evidence of altered synaptic pruning in either human phenotype.** ([pubmed.ncbi.nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/28283069/?utm_source=openai))

**These examples illustrate why gene annotation and statistical association must remain separate. A gene’s known function can guide a follow-up hypothesis, but it cannot convert a TWAS sign into evidence that the annotated process is increased or decreased. Colocalization, fine-mapping, measured expression and experimental perturbation would be required before a mechanistic direction could be proposed with confidence.**

## **Exploratory aggregate signals**

**The within-trait enrichment summaries reproduced several large descriptive contrasts. Anxiety had a positive GOBP Cellular Senescence Stouffer statistic and negative Adult Astrocyte and NAD-Binding statistics, whereas OCD had positive Reactome Intrinsic Apoptosis and negative Synapse-Pruning statistics. These contrasts can be reported as exploratory observations because their nominal permutation p-values were below 0.05. None, however, survived enrichment FDR correction.**

**The theme results further limited interpretation of those individual lists. Collapsing overlapping annotations into unique genes produced no significant theme-level difference for senescence, apoptosis, glia, complement/pruning, NAD or insulin/GLP-1. Reactome Cellular Senescence and Reactome Senescence were identical among the observed genes, while other list pairs had substantial overlap. Agreement between such lists is therefore not an independent replication.**

**Leave-out sensitivity provided another reason for caution. One-third of the evaluable gene-set–trait summaries changed direction when sign-flip drivers were removed, and 15 of 39 eligible sets changed direction after removing only the leading opposite-sign gene. These results do not invalidate the individual gene associations. They show instead that an aggregate Stouffer sign can be an unstable summary of a mixture containing concordant genes, opposite genes and extreme residuals.**

## **Shared profiles and opposite signs**

**At first sight, positive cross-trait correlations may appear inconsistent with 811 opposite-sign genes. They describe different properties of the data. A positive correlation means that genes with relatively high Z-scores in one trait tend, on average, to rank higher in the other trait. It does not require every gene to have the same sign. Large gene sets can therefore have a positive overall correlation while containing a substantial minority of genes in opposite quadrants.**

**The tissue-replication criterion strengthened the descriptive gene list by requiring the direction to recur across at least three shared tissues. It did not constitute independent cohort replication because every tissue model used the same OCD and anxiety GWAS summary statistics, and eQTL prediction models across brain tissues are correlated. The 307-gene list is therefore best treated as a prioritized set for independent evaluation rather than a catalogue of established disease-specific genes.**

## **Clinical and translational implications**

**The present results do not justify treatment selection, drug-repurposing recommendations or clinical biomarker claims. The set-level analyses did not establish distinct apoptosis/pruning and senescence/astrocyte axes, and the gene-level associations have not undergone colocalization or functional validation. In particular, these data do not support recommending senolytics, NAD precursors, GLP-1 receptor agonists, BCL2-modifying agents or neurostimulation on the basis of the reported TWAS patterns.**

**The immediate translational value is narrower. The prioritized genes can be examined in independent OCD and anxiety GWAS, subjected to colocalization and locus fine-mapping, compared with observed brain or peripheral expression data, and tested for association with symptom dimensions. A reproducible cross-trait gene signature might eventually contribute to stratification research, but that application remains untested.**

## **Strengths**

**The analysis used recent, large GWAS datasets and compared the same gene symbols across the two traits. It distinguished profile similarity from differences in mean Z, collapsed overlapping annotations into unique-gene themes, separated opposite signs from same-sign magnitude differences, required multi-tissue directional recurrence for the primary gene list, and directly quantified leave-one-out instability. These steps reduced several forms of double counting that would otherwise have exaggerated the apparent convergence of related gene sets.**

## **Limitations**

**Several limitations should be considered. First, S-PrediXcan estimates genetically predicted rather than observed expression. No brain expression was measured in the OCD or anxiety GWAS participants. The analysis also did not include colocalization, conditional analysis or HEIDI-type testing, so shared linkage disequilibrium between an eQTL and a trait-associated variant remains a possible explanation for any TWAS association.**

**Second, the upstream S-PrediXcan covariance/LD reference and any prediction-performance R² threshold were not preserved in the attached downstream files. Their absence limits full reconstruction of the upstream analysis.**

**Third, the OCD phenotype was case-control, whereas the anxiety phenotype was a quantitative symptom score. Their sample sizes and effective statistical power differed substantially. A larger Z-score in one phenotype may therefore reflect power or phenotype construction rather than a stronger biological effect.**

**Fourth, gene-set Stouffer statistics treat gene associations as approximately independent, although linkage disequilibrium, shared eQTLs and co-regulation induce correlation among genes. The permutation procedure used random genes of equal set size but did not explicitly preserve local LD, gene density, expression-model performance or co-expression structure.**

**Fifth, many lists overlapped. Theme collapse reduced but did not remove all dependence because genes may still enter several biological themes. The pipeline files labelled “family-wise FDR” corrected p-values separately within each gene-set run rather than across all 42 sets; their 22 surviving entries should not be interpreted as 22 study-wide independent discoveries.**

**Sixth, tissue-level recurrence does not provide independent replication because all six tissues used the same GWAS data, and brain expression models share eQTL architecture. The analysis was restricted to six bulk-tissue models and could not identify the relevant cell type.**

**Seventh, 33 gene-set–trait summaries were directionally unstable after removal of sign-flip drivers. Fifteen sets also changed sign after removal of a single leading opposite-sign gene. Aggregate directions from those lists require particular caution.**

**Eighth, MHC genes share extensive linkage disequilibrium and were treated as one locus. Finally, both source GWAS were restricted to individuals of European ancestry, limiting generalizability to other ancestral groups.**

## **Future directions**

**The first priority is replication of the 307 tissue-replicated opposite-sign genes in independent OCD and quantitative anxiety datasets. Locus-level colocalization should then test whether the same causal variant is likely to underlie the expression and phenotype associations. Fine-mapping and conditional analysis could distinguish independent signals within recurrent loci such as the MHC.**

**Observed-expression studies should test whether the TWAS directions appear in relevant brain or peripheral tissues, while single-cell or cell-type-aware models could assess whether glial, neuronal or vascular compartments contribute to the associations. Cross-ancestry analyses are also needed. Only after those steps would it be appropriate to investigate whether any reproducible gene-level pattern predicts symptom dimensions, illness course or treatment response.**

---

# **Conclusions**

**OCD and quantitative generalized-anxiety liability showed significant similarity in their gene-level TWAS profiles within several curated gene sets. At the same time, many individual genes had opposite trait-level signs, including 307 |Z|-gated genes whose direction recurred across multiple shared brain tissues. No individual gene set survived the dedicated paired-Wilcoxon FDR analysis, and no unique-gene biological theme survived theme-level correction. Nominal senescence, astrocyte, apoptosis, pruning and NAD-related enrichment patterns were exploratory and several aggregate directions were sensitive to one or a few genes.**

**The findings therefore support a combination of shared transcriptomic profile structure and gene-level statistical divergence rather than two established biological or therapeutic axes. The prioritized genes provide targets for replication, colocalization and measured-expression studies, but they should not yet be interpreted as causal mechanisms, biomarkers or treatment targets.**

---

## **Declarations**

### **Ethics approval and consent to participate**

This study used publicly available, de-identified genome-wide association study summary statistics and secondary S-PrediXcan output files. No individual-level participant data were accessed, and no new human participants were recruited. Accordingly, institutional ethics approval and participant consent were not required for this secondary computational analysis.

### **Consent for publication**

Not applicable. This manuscript does not contain identifiable individual-level data or images.

### **Availability of data and materials**

The study used previously published genome-wide association study summary statistics and downstream S-PrediXcan results. Access to the original GWAS summary statistics is subject to the data-use conditions and availability policies of the respective source studies. The derived analysis outputs and computational workflow are available from the corresponding author upon reasonable request, subject to any applicable restrictions on redistribution of source data.

### **Code availability**

The analysis code is publicly available in the GitHub repository:

> Cheung N. *086Dv4—Shared Gene-Set TWAS Profiles and Tissue-Replicated Gene-Level Divergence Between OCD and GAD*. GitHub repository. Available at: [https://github.com/cheungngo/086Dv4-Shared-Gene-Set-TWAS-Profiles-and-Tissue-Replicated-Gene-Level-Divergence-Between-OCD-and-GAD](https://github.com/cheungngo/086Dv4-Shared-Gene-Set-TWAS-Profiles-and-Tissue-Replicated-Gene-Level-Divergence-Between-OCD-and-GAD)

The repository contains the Python Jupyter notebook used for gene-set loading and harmonization, S-PrediXcan result processing, cross-tissue Stouffer meta-Z calculation, gene-set enrichment and proximity analyses, paired and unpaired statistical testing, multiple-testing correction, permutation and bootstrap procedures, gene-level sign classification, and leave-one-out influence analyses. The notebook also includes input-provenance procedures that record file metadata and SHA-256 hashes when the analysis is executed.

### **Competing interests**

The author declares no competing interests.

### **Funding**

This research received no specific grant from any funding agency in the public, commercial, or not-for-profit sectors.

### **Author contributions**

N.C. conceived the study, developed the analytical framework, performed the computational analyses, interpreted the results, and drafted and revised the manuscript.

### **Acknowledgements**

The author acknowledges the investigators and participants of the OCD and generalized-anxiety genome-wide association studies and the GTEx Consortium for making the underlying resources available.

### **Disclaimer**

The analyses were exploratory and based on genetically predicted rather than directly measured gene expression. The reported associations do not by themselves establish causality, altered observed expression, biological pathway activation, biomarkers, molecular subtypes, or treatment targets. Independent replication, colocalization, fine-mapping, and validation using measured expression are required.

---

# **References**

1. Ruscio AM, Stein DJ, Chiu WT, Kessler RC. The epidemiology of obsessive-compulsive disorder in the National Comorbidity Survey Replication. Mol Psychiatry. 2010;15(1):53-63. doi:10.1038/mp.2008.94.

2. Torres AR, Fontenelle LF, Shavitt RG, et al. Comorbidity variation in patients with obsessive-compulsive disorder according to symptom dimensions: results from a large multicentre clinical sample. J Affect Disord. 2016;190:508-516. doi:10.1016/j.jad.2015.10.051.

3. **Citkowska-Kisielewska A, Rutkowski K, Mielimąka M, Sobański JA, Dembińska E. Obsessive-compulsive symptoms in obsessive-compulsive disorder and in generalized anxiety disorder: occurrence and correlations. J Psychiatr Pract. 2020;26(2):101-119. doi:10.1097/PRA.0000000000000451.**

4. **Drost J, Van der Does W, van Hemert AM, Penninx BWJH, Spinhoven P. Repetitive negative thinking as a transdiagnostic factor in depression and anxiety: a conceptual replication. Behav Res Ther. 2014;63:177-183. doi:10.1016/j.brat.2014.06.004.**

5. Polderman TJC, Benyamin B, de Leeuw CA, et al. Meta-analysis of the heritability of human traits based on fifty years of twin studies. Nat Genet. 2015;47(7):702-709. doi:10.1038/ng.3285.

6. **Strom NI, Gerring ZF, Galimberti M, et al. Genome-wide analyses identify 30 loci associated with obsessive-compulsive disorder. Nat Genet. 2025;57(6):1389-1401. doi:10.1038/s41588-025-02189-z.** ([pubmed.ncbi.nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/40360802/?utm_source=openai))

7. **Skelton M, Mitchell BL, Assary E, et al. Genome-wide meta-analysis of quantitatively measured generalized anxiety symptoms in individuals of European ancestry. Nat Hum Behav. Published online June 9, 2026\. doi:10.1038/s41562-026-02476-7.** ([pubmed.ncbi.nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/42265330/?utm_source=openai))

8. Lee PH, Anttila V, Won H, et al. Genomic relationships, novel loci, and pleiotropic mechanisms across eight psychiatric disorders. Cell. 2019;179(7):1469-1482.e11. doi:10.1016/j.cell.2019.11.020.

9. **Gillan CM, Fineberg NA, Robbins TW. A trans-diagnostic perspective on obsessive-compulsive disorder. Psychol Med. 2017;47(9):1528-1548. doi:10.1017/S0033291716002786.**

10. Insel T, Cuthbert B, Garvey M, et al. Research Domain Criteria: toward a new classification framework for research on mental disorders. Am J Psychiatry. 2010;167(7):748-751. doi:10.1176/appi.ajp.2010.09091379.

11. Cuthbert BN, Insel TR. Toward the future of psychiatric diagnosis: the seven pillars of RDoC. BMC Med. 2013;11:126. doi:10.1186/1741-7015-11-126.

12. Fineberg NA, Hollander E, Pallanti S, et al. Clinical advances in obsessive-compulsive disorder: a position statement by the International College of Obsessive-Compulsive Spectrum Disorders. Int Clin Psychopharmacol. 2020;35(4):173-193. doi:10.1097/YIC.0000000000000314.

13. Bandelow B, Michaelis S, Wedekind D. Treatment of anxiety disorders. Dialogues Clin Neurosci. 2017;19(2):93-107. doi:10.31887/DCNS.2017.19.2/bbandelow.

14. **Stein DJ, Costa DLC, Lochner C, et al. Obsessive-compulsive disorder. Nat Rev Dis Primers. 2019;5(1):52. doi:10.1038/s41572-019-0102-3.**

15. Visscher PM, Wray NR, Zhang Q, et al. 10 years of GWAS discovery: biology, function, and translation. Am J Hum Genet. 2017;101(1):5-22. doi:10.1016/j.ajhg.2017.06.005.

16. Gusev A, Ko A, Shi H, et al. Integrative approaches for large-scale transcriptome-wide association studies. Nat Genet. 2016;48(3):245-252. doi:10.1038/ng.3506.

17. Wainberg M, Sinnott-Armstrong N, Mancuso N, et al. Opportunities and challenges for transcriptome-wide association studies. Nat Genet. 2019;51(4):592-599. doi:10.1038/s41588-019-0385-z.

18. Barbeira AN, Dickinson SP, Bonazzola R, et al. Exploring the phenotypic consequences of tissue-specific gene expression variation inferred from GWAS summary statistics. Nat Commun. 2018;9(1):1825. doi:10.1038/s41467-018-03621-1.

19. **GTEx Consortium. The GTEx Consortium atlas of genetic regulatory effects across human tissues. Science. 2020;369(6509):1318-1330. doi:10.1126/science.aaz1776.**

20. McEwen BS, Bowles NP, Gray JD, et al. Mechanisms of stress in the brain. Nat Neurosci. 2015;18(10):1353-1363. doi:10.1038/nn.4086.

21. Imai S, Guarente L. NAD+ and sirtuins in aging and disease. Trends Cell Biol. 2014;24(8):464-471. doi:10.1016/j.tcb.2014.04.002.

22. Lautrup S, Sinclair DA, Mattson MP, Fang EF. NAD+ in brain aging and neurodegenerative disorders. Cell Metab. 2019;30(4):630-655. doi:10.1016/j.cmet.2019.09.001.

23. Epel ES, Blackburn EH, Lin J, et al. Accelerated telomere shortening in response to life stress. Proc Natl Acad Sci U S A. 2004;101(49):17312-17315. doi:10.1073/pnas.0407162101.

24. **Gorgoulis V, Adams PD, Alimonti A, et al. Cellular senescence: defining a path forward. Cell. 2019;179(4):813-827. doi:10.1016/j.cell.2019.10.005.**

25. Wood J, Ahmari SE. A framework for understanding the emerging role of corticolimbic-ventral striatal networks in OCD-associated repetitive behaviors. Front Syst Neurosci. 2015;9:171. doi:10.3389/fnsys.2015.00171.

26. Verkhratsky A, Nedergaard M, Hertz L. Why are astrocytes important? Neurochem Res. 2015;40(2):389-401. doi:10.1007/s11064-014-1403-2.

27. Holst JJ. The physiology of glucagon-like peptide 1\. Physiol Rev. 2007;87(4):1409-1439. doi:10.1152/physrev.00034.2006.

28. **Subramanian A, Tamayo P, Mootha VK, et al. Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proc Natl Acad Sci U S A. 2005;102(43):15545-15550. doi:10.1073/pnas.0506580102.**

29. **Liberzon A, Birger C, Thorvaldsdóttir H, Ghandi M, Mesirov JP, Tamayo P. The Molecular Signatures Database Hallmark Gene Set Collection. Cell Syst. 2015;1(6):417-425. doi:10.1016/j.cels.2015.12.004.**

30. **Gene Ontology Consortium. The Gene Ontology knowledgebase in 2023\. Genetics. 2023;224(1):iyad031. doi:10.1093/genetics/iyad031.**

31. **Gillespie M, Jassal B, Stephan R, et al. The Reactome pathway knowledgebase 2022\. Nucleic Acids Res. 2022;50(D1):D687-D692. doi:10.1093/nar/gkab1028.**

32. **Kanehisa M, Furumichi M, Sato Y, Kawashima M, Ishiguro-Watanabe M. KEGG for taxonomy-based analysis of pathways and genomes. Nucleic Acids Res. 2023;51(D1):D587-D592. doi:10.1093/nar/gkac963.**

33. **Martens M, Ammar A, Riutta A, et al. WikiPathways: connecting communities. Nucleic Acids Res. 2021;49(D1):D613-D621. doi:10.1093/nar/gkaa1024.**

34. **Benjamini Y, Hochberg Y. Controlling the false discovery rate: a practical and powerful approach to multiple testing. J R Stat Soc Series B Stat Methodol. 1995;57(1):289-300.**

35. **Lin LI-K. A concordance correlation coefficient to evaluate reproducibility. Biometrics. 1989;45(1):255-268.**

36. **Taylor AMR, Rothblum-Oviatt C, Ellis NA, et al. Chromosome instability syndromes. Nat Rev Dis Primers. 2019;5(1):64. doi:10.1038/s41572-019-0113-0.**

37. **Weir HJM, Lane JD, Balthasar N. SIRT3: a central regulator of mitochondrial adaptation in health and disease. Genes Cancer. 2013;4(3-4):118-124. doi:10.1177/1947601913476949.**

38. **Chen G, Goeddel DV. TNF-R1 signaling: a beautiful pathway. Science. 2002;296(5573):1634-1635. doi:10.1126/science.1071924.**

39. **Fumagalli M, Camus SM, Diekmann Y, et al. Genetic diversity of CHC22 clathrin impacts its function in glucose metabolism. eLife. 2019;8:e41517. doi:10.7554/eLife.41517.**

40. **Saxton RA, Sabatini DM. mTOR signaling in growth, metabolism, and disease. Cell. 2017;168(6):960-976. doi:10.1016/j.cell.2017.02.004.**

41. **Filipello F, Morini R, Corradini I, et al. The microglial innate immune receptor TREM2 is required for synapse elimination and normal brain connectivity. Immunity. 2018;48(5):979-991.e8. doi:10.1016/j.immuni.2018.04.016.**

