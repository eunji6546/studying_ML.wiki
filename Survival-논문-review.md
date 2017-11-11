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

ING 
