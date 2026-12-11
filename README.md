# Differential Expression Analysis of colorectal tumour  (GSE50760)

## Question
What changes are seen in the gene expression when normal colon tissue becomes a tumour? 

## Data
GSE50760: bulk RNA-seq of normal colon, primary tumour and liver metastasis from 18 CRC patients. Three tissues from each patient were sampled: normal colon, primary tumour in colon, metases in liver. Hence, totalling upto 54 samples. For the analysis, only 36 samples (normal and primary colon samples were utilised). 

The downloaded data can be found in the data folder. 


## Methods
1. QC: filtered genes (≥10 reads in ≥18 samples → 19,568 genes), PCA on log-CPM
2. Differential expression: PyDESeq2, paired design (~ patient + condition), tumour vs normal
3. Pathway analysis: preranked GSEA (gseapy) on the Wald statistic, MSigDB Hallmark

## Results
### QC
Within the PCA plot of all 54 samples, PC1 mainly separates the liver metases from the normal and tumour samples and accounts for about 62%. 
PC2 is separating out the normal and tumour samples, totaling to 15.5%. 
Some tumour samples can also contain the normal tissue sample causing it to be adjacent to those regions. 

### Differential expression
The analysis showed that 3013 genes were differentially expressed, 
with 1040 upregulated and 1973 downregulated genes. 
The top 5 downregulated genes were OTOP2, CA7, SPIB, UNC5C, BEST4. 
Loss of OTOP2, CA7, SPIB, BEST4 have been associated with loss of colon identity. 

The top 5 upregulated genes were WNT2, CST1, ETV4, INHBA, KRT80 
and they support oncogenic characteristics (cell proliferation, EMT, survival) of tumour cells. 


### Pathways
The GSEA dot plot showcased pathways that are upregulated support the tumour cells to proliferate (e2f. g2m checkpoint, myc targets), 
increase growth signalling (mtorc1), assist emt, support angiogenesis, energy harvesting via glycolysis, cholesterol homeostatis, 
while xenobiotic, heme & fatty acid metabolism are downregulated, along with oxidative phosphorylation. All these changes allow the 
normal colon cells to switch up their source of energy and showcase metastatic features. 
The colon cells have lost their identity at this stage.  

## Limitations
- Metastasis samples contain liver tissue (not analysed for DE)
- Variable tumour purity
- 18 patients; findings are associations, not causal

## Respository Layout 
notebooks/
  01_load_and_qc.ipynb              
  02_differential_expression.ipynb  
  03_pathway_enrichment.ipynb       
results/
  figures/                          PCA, volcano and GSEA plots
  de_tumor_vs_normal.csv            full DE results
  de_significant_genes.csv          significant genes only
  gsea_hallmark.csv                 GSEA results
data/                               data files 

## How to run
pip install -r requirements.txt

1. download data
2. run notebooks 01 → 03

## References
Kim S-K et al. (2014). A nineteen gene-based risk score classifier predicts prognosis of colorectal cancer patients. Molecular Oncology. (Source of GSE50760.)
Muzellec B et al. PyDESeq2: a python package for bulk RNA-seq differential expression analysis. Bioinformatics (2023).
Fang Z et al. GSEApy: a comprehensive package for performing gene set enrichment analysis in Python. Bioinformatics (2023).
Liberzon A et al. (2015). The Molecular Signatures Database Hallmark Gene Set Collection. Cell Systems.