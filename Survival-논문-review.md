### Training Dataset 

multi-omics HCC data from the TCGA portal (https://tcga- data.nci.nih.gov/tcga/)에서 360 samples 를 얻음. 

- RNA- seq data (UNC IlluminaHiSeq_RNASeqV2; Level 3)
- miRNA-seq data (BCGSC IlluminaHiSeq_miRNASeq; Level 3)
- DNA methylation data (JHU-USC HumanMethylation450; Level 3) : For the DNA methylation, we mapped CpG islands within 1500 bp of transcription start sites (TSS) of genes and averaged their methylation values.
- and the clinical information. 

missing value 에 대해서는 
- 20%이상의 환자에 대해 missing이면 그 해당 feature(e.g. genes)를 삭제 
- R impute package 의 impute function 을 이용 ... (Xiang, Q. et al. Missing value imputation for microarray gene expression data using histone acetylation information. BMC Bioinformatics 9, 252 (2008).)
- 모든 sample에 대해 0인 진 제거 

### Validation Dataset 

1. LIRI-JP cohort, RNA-seq, 230 samples from ICGC portal (https://dcc.icgc.org/projects/LIRI-JP) : primarily infected with HBV/HCV37. We used the normalized read count values given in the gene expression file. - read 갯수로 정량화하였다.. 

2. NCI cohort, GSE14520-microarray gene expression, 221 samples : primarily associated with HBV infection. Log2 Robust Multi-array Average (RMA)-calculated signal intensity values provided by the authors were used for analysis.

3. Chinese cohort, GSE31384-miRNA expression, 166 pairs of HCC/matched noncancerous normal tissue samples : the data were already log2 transformed, we used unit-scale normalization.

4. E-TABM-36-microarray gene expression, 40 HCC samples : We used the CHPSignal values for the further processing as a measure of gene expression.

5. DNA Methylation, 27 samples : genome-wide methylation profiling from Illumina HumanMethylation450 BeadChip platform40. Probe to gene conversion was done the same way as for TCGA HCC methylation data.

## Deep Learning Framework 

### Structure 

/Users/arent/Desktop/스크린샷 2017-11-11 오후 2.07.48.png

### Autoencoder 
/Users/arent/Desktop/스크린샷 2017-11-10 오후 5.11.50.png

- 5 개의 layer로 구성: an input layer, a hidden layer for encoding, a bottleneck layer, a hidden layer for decoding, and an output layer.

- Input :  'Training Dataset'에 있는대로 pre-process된 3가지 TCGA HCC omics data sets을 인풋으로 사용. (15,629 genes from RNA-seq, 365 miRNAs from miRNA-seq, and 19,883 genes from DNA methylation data as input features.). Stacked the 3 matrices that are unit-norm scaled by sample. 

- Autoencoder : feedforward, non-recurrent neural network. Activation Function은 tanh사용. Objective function 은 logloss. Overfitting을 control하기 위해서 L1 regularization penalty on the coefficient weight Wi, and a L2 regularization penalty on the hidden nodes activities. -> /Users/arent/Desktop/스크린샷 2017-11-11 오후 2.13.51.png

- Bottleneck Layer for feature selection and K-means clustering : bottleneck layer로부터 100개의 new transformed feature 얻었고 그 중에서도 더 survival과 관련된 피쳐를 얻기위해 이 바틀넥 층의 각각의 노드에 대해 각 샘플에대한 activity를 계산, Cox-PH model을 만들고 significant 한 node ( log-rank p-value <0.05) 를 선정하니 37개. 이 37개로 kmeans clustering 해봤는데, metrics로 silhouette index and the Calinski-Harabasz criterion 해보니 optimal 한 클러스터 갯수가 2였음. 

- Supervised Classification : k means clustering (from sklearn)로 얻은 label를 이용해 SVM supervised classification model을 만듦. 먼저 training set 과 validation set 를 common feature로 추린 후 validation set을 트레이닝 셋의 mean과 std로 robust scale. ANOVA F-values 을 이용해 clustering label과 correlated된 상위 N개의 feature를 골라냄. 여기서는 200 for mRNAs, 200 for methylation and 50 for miRNAs. 5-fold CV, Grid Search(from ANOVA)를 통해 hyperparameters를 찾아냄. 

- Robustness Assessment : 60:40 으로 training, testing 진행. 5 fold로 나누고 각 fold를 짝지어 (10가지) pair를 testing에, 나머지를 트레이닝, 모델 만드는데에 사용. 

### Evaluation metrics for models

- Concordance index (C-index) : A C-index score around 0.70 indicates a good model, whereas a score around 0.50 means random background. 이 c-index를 얻기 위해서 먼저 training dataset (cluster labels and survival data)으로 Cox-PH model을 만들고, predict survival using the labels of the test/validation dataset. We then calculated the concordance index (c-index) using function concordance.index in R survcomp package

- Log-rank p-value of Cox-PH regression : 두 개의 클러스터 그룹에 대해 Kaplan-Meier survival curves를 그리고 그들간의 survival difference 의 log rank p value 를 계산. @@ sample 수가 적은 데이터셋에 대해 amplication 한다는데 이게 replacement를 어디서 가지고 오는건지 잘 모르겠어요 !! @@ 

- Brier score : measures the accuracy of probabilistic prediction. larger score indicates higher inaccuracy. 

### Functional analysis
2가지 survival risk subtypes of TCGA HCC samples 사이의 characteristic를 이해하기 위해 여러가지로 분석해봄 

- TP53 mutation analysis: TP53 gene의 somatic mutation frequency distributions. performed Fisher’s test on TP53 mutation between two survival risk groups. 

- Clinical covariate analysis : Fisher’s exact tests 로 combined Cox-PH model with survival risk classification and clinical data와 only clinical data 만을 가지고 Cox-PH model 만든 것을 비교 ( @@ <= 왜지..) 

- Differential Expression : 2 subtypes 사이에 differential expression gene을 찾기위해 analyze. (발현량 차이가 있는 gene을 찾기위해 인 것 같음). Used DESeq2 package to identify the differential gene and miRNA expression between the 2 subtypes (false discovery rate, or FDR <0.05). log2 fold change greater than 1 as filtering for mRNA/miRNA. ... 뒤에 내용은 도저히 모르겠어요 ㅠㅠ @@ 

- Enriched pathway analysis : upregulated and downregulated genes 를 DAVID를 이용해 KEGG(pathway database)를 바탕으로 pathway analysis. We used a p-value threshold of 0.10 to consider a pathway significant

## Result 

### Two differential survival subtypes are identified in TCGA multi-omics HCC data
- 2개의 cluster로 나누는게 좋았다 : 앞서 autoencoder에서 설명되었던 bottleneck layer 에서 feature selection, K-means clustering을 했을 때, silhouette index and the Calinski-Harabasz criterion 값이 K=2일때 가장 높았고 survival curve 도 2개의 서브 클러스터로 나뉘는 모습을 보였음. (사진) 두 개로 clustering 되도록 하는 SVM classification model 을 60/40으로 CV했을때 C-index로 accuracy를, Brier score로 에러를 계산해보았는데, training data에서 high C-index (0.70±0.04), low brier score (0.19±0.01), and significant average log-rank p-value (0.001) on survival difference, 3-omics held-out testing data에 대해서도 C-index=0.69±0.08, Brier score=0.20±0.02, and average survival p-value=0.005 로 비슷하게 나왔다. multi-omics모델을 하나의 omic set에 대해서만 테스트 해보았을때도 꽤 괜찮은 결과가 나왔다. (표) 
- PCA보다 AutoEncoder가 더 좋았다. 
- Model 을 만드는데 있어서도 single omics DL model보다 multi-omics 일때가 CV상으로 더 좋았다. 

### The survival subtypes are robustly validated in five independent cohorts
- 5가지 cohort 에 대해 validation 해보았는데 good C-index, low Brier error rate and significant log-rank p-values.  샘플 수가 적은 코홋에 대해서도 높은 c-index가 나왔고, resampling 후에 p-value도 significant 했다. 
(테이블2) 

### Adding clinical information does not improve DL-based multi-omics model
- only clinical feature만 사용해 survival prediction 을 해보았을 때 poor performance. 
- k means clustering 하기 전에 clinical features를 더하고 진행해보았을 때에도 not better이었다. 
(테이블3)
- 따라서 clinical features가 없어도 multi-omics model performs well. 

### Associations of survival-subgroups with clinical covariates
- between the two survival subgroups and the clinical variables from TCGA cohort에 대해 Fisher’s exact test했을 때, 'grade'와 'stage'만 survival 과 associate 되어 있었다. 
- HCC 는 HBC, HCV, and alcohol과 같은 요소들에 의해 악화되기 때문에, 이 risk factors로 subpopulation 을 만들어 각각에 대해 테스트 해보았음. 모든 risk factor categories에서 c-index는 높고 Brier scores 는 낮은 편이었음. p-value는 HCV infected patients(n=31)를 제외하고 significant했음. HCV infected patients의 p-value가 non-significant한것은 n이 작기 때문일 것. 
(테이블4) 

### Functional analysis of the survival-subgroups in TCGA HCC samples
- two identified subtypes 사이의 differential gene expression을 찾기 위해 used DESeq2 package, apply the filter of log2 fold change >1 and FDR <0.05 => obtained 820 up-regulated and 530 down-regulated genes in the aggressive sub-cluster S1. 
- 암 관련 유전자, 이전의 HCC연구 결과와 부합하는 subtype 이었다 : S1의 up-regulated genes에는 temness marker gene, EPCAM (P=5.7e-6), KRT19 (P=6.7e-15) and tumor marker BIRC5 (P=1.2e-13) genes가 포함되어있었고, 이전 HCC연구에서 보여진 expression 양상과 비슷한 18 genes (ADH1B, ALDOA, APOC3, CYP4F12, EPHX2, KHK, PFKFB3, PKLR, PLG, RGN, RGS2, RNASE4, SERPINC1, SLC22A7, SLC2A2, SPHK1, SULT2A1, TM4SF1)들도 포함되어있었다. 
- Pathway관점에서도 잘 나뉜 subtype이었다 : 위의 differentially expressed genes를 이용해 KEGG pathway analysis 를 통해 pinpoint the pathways enriched in two subtypes. 결과는 different and almost disjoint pathway로 이 서브타입이 pathway level에서도 distinct subgroup임을 알 수 있음. (S1에서는 cancer related pathways, Wnt signaling pathway, PI3K-Akt signaling pathway etc가 많았고 S2에서는 metabolism related pathways including drug metabolism, amino acid and fatty acid metabolism etc가 많았다.) 
