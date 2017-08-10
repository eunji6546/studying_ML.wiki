# 0. 해야할 것 
- GO term 적용
- Pearson, RMSE mean 값 

# 1. Test gene set구성 
 * Regression model을 KNN을 쓴 것과 RandomForest를 쓴 것
 * target protein이 있는 것과 없는 것 
   : 인풋은 유전자의 list이고 그 각각의 프로틴을 모두 predict 한 것과 그 gene list중 한 gene에 대한 protein을 target으로 정하고 target이 아닌 gene의 protein은 학습을 위한 feature로 들어가는 것 두 경우가 있습니다.
 * 인풋 gene list의 구성이 
    - breast cancer에서 보편적으로(?) mutated 되는 gene 상위 10개 + breast cancer에서 CNA gene 상위 10개 
    - 와 위의 각각 gene의 coexpressed genes들 
    + GO term으로 선별한 gene(아직안함) 
 * 환자 데이터 (보라언니가 올려주신 추가 데이터)를 넣지 않은 것과 넣은 것 


Cross validation은 

     cv = KFold(n_splits=4, shuffle=True, random_state=0)

Pearson 은 scipy.stats.pearsonr(), RMSE는 np.sqrt(np.mean(np.square(~))) 사용, NRMSE는 일단 무시하셔도 좋을 것 같습니다.. 


# 2. 결과 비교 (데이터가 너무 길어서 뒤에 붙입니다.) 

- 일단 Pearson 값이 0.6을 넘는게 하나도 없습니다.. 

- many gene-> one target 에서 NDRG1 은 꾸준이 0.5를 넘는 편이나 많아야 0.58-59 선 
- KNN 보다 RandomForestRegressor이 근소하게 Pearson 이 높게 나오는 편 
- 아직 GO term 적용은 안해보았지만 크게 의미 있는 값이 나오리라고 기대되지는 않습니다. ㅠㅠ  

# 3. 결과 데이터 
## Gene 1개의 cna, rna -> protein & without Patients

> ===  KNN & one gene - one target ===== <br /> 
PIK3CA_protein :: Pearson 0.304301 NRMSE 0.291721 RMSE 0.346818<br /> 
TP53_protein :: Pearson 0.304081 NRMSE 0.307253 RMSE 0.630836<br /> 
CDH1_protein :: Pearson 0.344017 NRMSE 0.214994 RMSE 0.611273<br /> 
GATA3_protein :: Pearson 0.423343 NRMSE 0.156668 RMSE 0.452918<br /> 
MAP3K1_protein :: Pearson 0.298252 NRMSE 0.238700 RMSE 0.411172<br /> 
SYNE1_protein :: Pearson 0.269110 NRMSE 0.230534 RMSE 0.274046<br /> 
MYC_protein :: Pearson 0.468577 NRMSE 0.468675 RMSE 0.495073<br /> 
RAD21_protein :: Pearson 0.318647 NRMSE 0.300322 RMSE 0.159009<br /> 
EXT1_protein :: Pearson 0.340012 NRMSE 0.334061 RMSE 0.509637<br /> 
CCND1_protein :: Pearson 0.379068 NRMSE 0.169378 RMSE 0.401288<br /> 
NDRG1_protein :: Pearson 0.307478 NRMSE 0.263125 RMSE 0.451327<br /> 
COX6C_protein :: Pearson 0.340989 NRMSE 0.274905 RMSE 0.492535<br /> 


> ===  RAND FOREST & one gene - one target ===== <br />
PIK3CA_protein :: Pearson 0.323801 NRMSE 0.268975 RMSE 0.309280<br /> 
TP53_protein :: Pearson 0.309222 NRMSE 0.294273 RMSE 0.650923<br /> 
CDH1_protein :: Pearson 0.353538 NRMSE 0.220647 RMSE 0.618182<br /> 
GATA3_protein :: Pearson 0.416318 NRMSE 0.163980 RMSE 0.465917<br /> 
MAP3K1_protein :: Pearson 0.297781 NRMSE 0.231460 RMSE 0.397708<br /> 
SYNE1_protein :: Pearson 0.307625 NRMSE 0.243372 RMSE 0.294357<br /> 
MYC_protein :: Pearson 0.463363 NRMSE 0.449130 RMSE 0.398439<br /> 
RAD21_protein :: Pearson 0.299153 NRMSE 0.300468 RMSE 0.159587<br /> 
EXT1_protein :: Pearson 0.336846 NRMSE 0.307049 RMSE 0.492154<br /> 
CCND1_protein :: Pearson 0.371931 NRMSE 0.172521 RMSE 0.414509<br /> 
NDRG1_protein :: Pearson 0.311033 NRMSE 0.263650 RMSE 0.463544<br /> 
COX6C_protein :: Pearson 0.338966 NRMSE 0.276061 RMSE 0.487168<br /> 

## Gene 1개의 cna, rna -> protein & WITH Patients
KNN : 의미없이 낮다.
RF : NDRG1 은 0.5-0.59, SYEN1은 0.5근처로 나오는 편 

## Gene group의 cna, ran, protein -> one target protein & without Patients 

### selected_genes = ['PIK3CA', 'TP53', 'CDH1','GATA3', 'MAP3K1','SYNE1','MYC',"RAD21","EXT1","CCND1","NDRG1","COX6C"](breast cancer에서 보편적으로(?) mutated 되는 gene 상위 10개 + breast cancer에서 CNA gene 상위 10개) <br />

> test(selected_genes) <br />
===  KNN & many genes - one target ===== <br />
PIK3CA_protein :: Pearson 0.464195 NRMSE 0.436465 RMSE 0.465732<br />
TP53_protein :: Pearson -0.039779 NRMSE 1.010217 RMSE 0.297464<br />
CDH1_protein :: Pearson 0.204335 NRMSE 0.860942 RMSE 0.244950<br />
GATA3_protein :: Pearson 0.334628 NRMSE 0.746041 RMSE 0.327312<br />
MAP3K1_protein :: Pearson 0.235003 NRMSE 0.509783 RMSE 0.414482<br />
**SYNE1_protein :: Pearson 0.531049 NRMSE 0.392685 RMSE 0.179500<br />**
MYC_protein :: Pearson 0.331059 NRMSE 0.612705 RMSE 0.827057<br />
RAD21_rotein :: Pearson 0.331072 NRMSE 0.715952 RMSE 0.245912<br />
EXT1_protein :: Pearson -0.092693 NRMSE 1.050997 RMSE 0.362532<br />
CCND1_protein :: Pearson 0.327804 NRMSE 0.542125 RMSE 0.322650<br />
NDRG1_protein :: Pearson 0.491271 NRMSE 0.392293 RMSE 0.137101<br />
COX6C_protein :: Pearson 0.189663 NRMSE 0.917663 RMSE 0.871938<br /><br />
===  RAND FOREST & many genes - one target ===== <br />
PIK3CA_protein :: Pearson 0.263047 NRMSE 0.466574 RMSE 0.562620<br />
TP53_protein :: Pearson 0.135014 NRMSE 1.108885 RMSE 0.532837<br />
CDH1_protein :: Pearson -0.019887 NRMSE 1.246351 RMSE 0.346251<br />
GATA3_protein :: Pearson 0.381294 NRMSE 0.931634 RMSE 0.426182<br />
MAP3K1_protein :: Pearson 0.148144 NRMSE 0.576520 RMSE 0.417972<br />
**SYNE1_protein :: Pearson 0.517657 NRMSE 0.397638 RMSE 0.304473<br />**
MYC_protein :: Pearson 0.217090 NRMSE 0.566058 RMSE 0.769758<br />
RAD21_protein :: Pearson 0.378771 NRMSE 0.707492 RMSE 0.272484<br />
EXT1_protein :: Pearson 0.068282 NRMSE 0.994610 RMSE 0.329673<br />
**CCND1_protein :: Pearson 0.509809 NRMSE 0.411990 RMSE 0.431045<br />**
NDRG1_protein :: Pearson 0.483058 NRMSE 0.433544 RMSE 0.173046<br />
COX6C_protein :: Pearson -0.006205 NRMSE 0.883949 RMSE 0.756584<br />

### 와 위의 각각 gene의 coexpressed genes들 

> selected_genes = ['PIK3CA','APPL1','PIK3R3','PIK3R1','PIK3R2']<br />
===  KNN & many genes - one target ===== <br />
PIK3CA_protein :: Pearson 0.265783 NRMSE 0.253679 RMSE 0.388830<br />
APPL1_protein :: Pearson 0.348919 NRMSE 0.216818 RMSE 0.189592<br />
PI3R3_protein :: Pearson 0.386604 NRMSE 0.264578 RMSE 0.708288<br />
PIK3R1_protein :: Pearson 0.315126 NRMSE 0.253954 RMSE 0.278710<br />
PIK3R2_protein :: Pearson 0.285616 NRMSE 0.245125 RMSE 0.192353<br />
===  RAND FOREST & many genes - one target ===== <br />
PIK3CA_protein :: Pearson 0.296435 NRMSE 0.243529 RMSE 0.412397<br />
APPL1_protein :: Pearson 0.371001 NRMSE 0.204196 RMSE 0.169683<br />
PIK3R3_protein :: Pearson 0.330065 NRMSE 0.265124 RMSE 0.718321<br />
PIK3R1_protein :: Pearson 0.346843 NRMSE 0.248545 RMSE 0.294498<br />
PIK3R2_protein :: Pearson 0.375555 NRMSE 0.286287 RMSE 0.196335<br />

> selected_genes = ['TP53','RFWD2','MYB','MDM2','MDM4','PML']<br />
===  KNN & many genes - one target ===== <br />
TP53_protein :: Pearson 0.299532 NRMSE 0.750390 RMSE 0.745194<br />
RFWD2_protein :: Pearson -0.048835 NRMSE 0.934193 RMSE 0.518182<br />
MYB_protein :: Pearson -0.089106 NRMSE 0.912003 RMSE 0.689019<br />
MDM2_protein :: Pearson nan NRMSE 0.978475 RMSE 0.592915<br />
**MDM4_protein :: Pearson 0.545875 NRMSE 0.417847 RMSE 0.688799<br />**
PML_protein :: Pearson 0.276897 NRMSE 1.021397 RMSE 0.686620<br />
===  RAND FOREST & many genes - one target ===== <br />
TP53_protein :: Pearson 0.239043 NRMSE 0.696100 RMSE 0.550593<br />
RFWD2_protein :: Pearson 0.062181 NRMSE 0.800838 RMSE 0.483534<br />
MYB_protein :: Pearson 0.199380 NRMSE 0.827815 RMSE 0.526179<br />
**MDM2_protein :: Pearson 0.553569 NRMSE 0.914708 RMSE 0.600845<br />**
MDM4_protein :: Pearson nan NRMSE 0.372866 RMSE 0.588362<br />
PML_protein :: Pearson 0.346046 NRMSE 0.832873 RMSE 0.463544<br />


> test(['CDH1','EGFR','PTPRM','CTNNB1'])<br />
===  KNN & many genes - one target ===== <br />
CDH1_protein :: Pearson 0.348444 NRMSE 0.181159 RMSE 0.289984<br />
EGFR_protein :: Pearson 0.363152 NRMSE 0.199708 RMSE 0.430265<br />
PTPRM_protein :: Pearson 0.259015 NRMSE 0.254822 RMSE 0.355557<br />
CTNNB1_protein :: Pearson 0.338279 NRMSE 0.212735 RMSE 0.293127<br />
===  RAND FOREST & many genes - one target ===== <br />
CDH1_protein :: Pearson 0.330948 NRMSE 0.195169 RMSE 0.268529<br />
EGFR_protein :: Pearson 0.341261 NRMSE 0.211459 RMSE 0.531121<br />
PTPRM_protein :: Pearson 0.263800 NRMSE 0.259467 RMSE 0.361195<br />
CTNNB1_protein :: Pearson 0.357235 NRMSE 0.207405 RMSE 0.250776<br />

> test(['GATA3','NR2F2','JUNB'])<br />
===  KNN & many genes - one target ===== <br />
GATA3_protein :: Pearson 0.422414 NRMSE 0.158230 RMSE 0.446094<br />
NR2F2_protein :: Pearson 0.300511 NRMSE 0.244118 RMSE 0.514243<br />
JUNB_protein :: Pearson 0.307822 NRMSE 0.237805 RMSE 0.409981<br />
===  RAND FOREST & many genes - one target ===== <br />
GATA3_protein :: Pearson 0.414926 NRMSE 0.163706 RMSE 0.434395<br />
NR2F2_protein :: Pearson 0.321515 NRMSE 0.245666 RMSE 0.503239<br />
JUNB_protein :: Pearson 0.267373 NRMSE 0.228509 RMSE 0.385409<br />

> test(['MAP3K1','HRAS','MAP2K4','CDC42'])<br />
===  KNN & many genes - one target ===== <br />
MAP3K1_protein :: Pearson 0.339619 NRMSE 0.240040 RMSE 0.259792<br />
HRAS_protein :: Pearson 0.345525 NRMSE 0.302728 RMSE 0.444767<br />
MAP2K4_protein :: Pearson 0.311973 NRMSE 0.215701 RMSE 0.286777<br />
CDC42_protein :: Pearson 0.278832 NRMSE 0.335184 RMSE 0.309404<br />
===  RAND FOREST & many genes - one target ===== <br />
MAP3K1_protein :: Pearson 0.300658 NRMSE 0.239764 RMSE 0.249856<br />
HRAS_protein :: Pearson 0.217338 NRMSE 0.300175 RMSE 0.442844<br />
MAP2K4_protein :: Pearson 0.318163 NRMSE 0.205681 RMSE 0.276522<br />
CDC42_protein :: Pearson 0.164508 NRMSE 0.338327 RMSE 0.301843<br />

> test(['SYNE1','SUN1','SUN2','SYNE2','NDE1','TERF2'])<br />
===  KNN & many genes - one target ===== <br />
SYNE1_protein :: Pearson 0.289459 NRMSE 0.263154 RMSE 0.296512<br />
SUN1_protein :: Pearson 0.308383 NRMSE 0.216020 RMSE 0.315366<br />
SUN2_protein :: Pearson 0.272810 NRMSE 0.222242 RMSE 0.357694<br />
SYNE2_protein :: Pearson 0.292965 NRMSE 0.212512 RMSE 0.237890<br />
NDE1_protein :: Pearson 0.331422 NRMSE 0.245793 RMSE 0.170791<br />
TERF2_protein :: Pearson 0.278429 NRMSE 0.215480 RMSE 0.189216<br />
===  RAND FOREST & many genes - one target ===== <br />
SYNE1_protein :: Pearson 0.274243 NRMSE 0.268637 RMSE 0.296555<br />
SUN1_protein :: Pearson 0.309805 NRMSE 0.214218 RMSE 0.283637<br />
SUN2_protein :: Pearson 0.312783 NRMSE 0.203193 RMSE 0.311645<br />
SYNE2_protein :: Pearson 0.304278 NRMSE 0.207110 RMSE 0.236242<br />
NDE1_protein :: Pearson 0.384539 NRMSE 0.243546 RMSE 0.169688<br />
TERF2_protein :: Pearson 0.279114 NRMSE 0.220092 RMSE 0.194003<br />

> test(['MYC','MAX','BCAT1','DDX18','MINA','ETV3'])
===  KNN & many genes - one target ===== <br />
MYC_protein :: Pearson 0.463279 NRMSE 0.387094 RMSE 0.437018<br />
MAX_protein :: Pearson 0.364903 NRMSE 0.434370 RMSE 0.539510<br />
BCAT1_protein :: Pearson 0.379937 NRMSE 0.423167 RMSE 0.688513<br />
DDX18_protein :: Pearson 0.463971 NRMSE 0.380782 RMSE 0.167325<br />
MINA_protein :: Pearson 0.472890 NRMSE 0.216645 RMSE 0.092840<br />
ETV3_protein :: Pearson 0.244240 NRMSE 0.457765 RMSE 0.982064<br />
===  RAND FOREST & many genes - one target ===== <br />
MYC_protein :: Pearson 0.467413 NRMSE 0.412991 RMSE 0.395503<br />
MAX_protein :: Pearson 0.437730 NRMSE 0.477359 RMSE 0.544910<br />
BCAT1_protein :: Pearson 0.373083 NRMSE 0.448534 RMSE 0.710969<br />
DDX18_protein :: Pearson 0.435152 NRMSE 0.389045 RMSE 0.165964<br />
MINA_protein :: Pearson 0.468748 NRMSE 0.226764 RMSE 0.131656<br />
ETV3_protein :: Pearson 0.224082 NRMSE 0.534066 RMSE 1.147370<br />

> test(['COX6C','COX7B','COX7C','COX6B1','COX6A1','COX5A'])<br />
===  KNN & many genes - one target ===== <br />
COX6C_protein :: Pearson 0.225376 NRMSE 0.273634 RMSE 0.705671<br />
COX7B_protein :: Pearson 0.319454 NRMSE 0.262516 RMSE 1.090094<br />
COX7C_protein :: Pearson 0.369555 NRMSE 0.299177 RMSE 0.505532<br />
COX6B1_protein :: Pearson 0.270410 NRMSE 0.272796 RMSE 0.281167<br />
COX6A1_protein :: Pearson 0.297103 NRMSE 0.218363 RMSE 0.323573<br />
COX5A_protein :: Pearson 0.275311 NRMSE 0.275243 RMSE 0.310290<br />
===  RAND FOREST & many genes - one target ===== 
COX6C_protein :: Pearson 0.343805 NRMSE 0.278671 RMSE 0.647167<br />
COX7B_protein :: Pearson 0.296480 NRMSE 0.285569 RMSE 1.217681<br />
COX7C_protein :: Pearson 0.383480 NRMSE 0.298126 RMSE 0.488607<br />
COX6B1_protein :: Pearson 0.285683 NRMSE 0.271249 RMSE 0.275016<br />
COX6A1_protein :: Pearson 0.262201 NRMSE 0.244269 RMSE 0.355358<br />
COX5A_protein :: Pearson 0.276036 NRMSE 0.269059 RMSE 0.313528<br />


> test(['RAD21','STAG1','STAG2','SMC3','SMC1A'])<br />
===  KNN & many genes - one target ===== <br />
RAD21_protein :: Pearson 0.344446 NRMSE 0.227217 RMSE 0.112784<br />
STAG1_protein :: Pearson 0.304048 NRMSE 0.215847 RMSE 0.152815<br />
STAG2_protein :: Pearson 0.396212 NRMSE 0.153427 RMSE 0.233865<br />
SMC3_protein :: Pearson 0.442755 NRMSE 0.119911 RMSE 0.107214<br />
SMC1A_protein :: Pearson 0.455776 NRMSE 0.111454 RMSE 0.095280<br />
===  RAND FOREST & many genes - one target ===== <br />
RAD21_protein :: Pearson 0.321361 NRMSE 0.234003 RMSE 0.123547<br />
STAG1_protein :: Pearson 0.298988 NRMSE 0.217902 RMSE 0.138661<br />
STAG2_protein :: Pearson 0.404505 NRMSE 0.149464 RMSE 0.215011<br />
SMC3_protein :: Pearson 0.436681 NRMSE 0.124966 RMSE 0.122559<br />
SMC1A_protein :: Pearson 0.454754 NRMSE 0.113483 RMSE 0.092864<br />

> test(['EXT1','EXT2','OSTF1','KIF2C'])<br />
모두 0.3 근처 

> test(['CCND1','CDK4','RB1','TFDP1','CDK6'])<br />
모두 0.3 근처 

> test(['NDRG1','ANXA5','CNDP2','MAOA','NDRG3','NDRG4'])<br />
모두 0.4 근처 

> result 


## Gene group의 cna, ran, protein -> one target protein & WITH Patients

### selected_genes = ['PIK3CA', 'TP53', 'CDH1','GATA3', 'MAP3K1','SYNE1','MYC',"RAD21","EXT1","CCND1","NDRG1","COX6C"](breast cancer에서 보편적으로(?) mutated 되는 gene 상위 10개 + breast cancer에서 CNA gene 상위 10개) <br />

> KNN,RF둘 다 SYEN1, NDRG1 이 0.5 약간 넘게 나오는 편, GATA3는 들쭉날쭉  

### 와 위의 각각 gene의 coexpressed genes들 


> test(['PIK3CA', 'APPL1', 'PIK3R3', 'PIK3R1' ,'PIK3R2'])<br />
test(['TP53','RFWD2','MYB','MDM2','MDM4','PML'])<br />
test(['CDH1','EGFR','PTPRM','CTNNB1'])<br />
test(['GATA3','NR2F2','JUNB'])<br />
test(['MAP3K1','HRAS','MAP2K4','CDC42'])<br />
test(['SYNE1','SUN1','SUN2','SYNE2','NDE1','TERF2'])<br />
둘다 의미없이 낮다 (0.3근처) <br />
test(['MYC','MAX','BCAT1','DDX18','MINA','ETV3'])<br />
===  KNN & many genes - one target ===== <br />
MYC_protein :: Pearson 0.466967 NRMSE 0.370703 RMSE 0.260127<br />
MAX_protein :: Pearson 0.410255 NRMSE 0.518634 RMSE 0.547322<br />
BCAT1_protein :: Pearson 0.367541 NRMSE 0.444220 RMSE 0.716398<br />
DDX18_protein :: Pearson 0.470053 NRMSE 0.362593 RMSE 0.153554<br />
MINA_protein :: Pearson 0.476109 NRMSE 0.225549 RMSE 0.134297<br />
ETV3_protein :: Pearson 0.465409 NRMSE 0.521920 RMSE 1.067980<br />
===  RAND FOREST & many genes - one target ===== <br />
MYC_protein :: Pearson 0.463947 NRMSE 0.379403 RMSE 0.322111<br />
MAX_protein :: Pearson 0.481129 NRMSE 0.476890 RMSE 0.529193<br />
BCAT1_protein :: Pearson 0.341051 NRMSE 0.504599 RMSE 0.748867<br />
DDX18_protein :: Pearson 0.463685 NRMSE 0.379216 RMSE 0.202458<br />
MINA_protein :: Pearson 0.471302 NRMSE 0.228135 RMSE 0.127544<br />
ETV3_protein :: Pearson 0.267283 NRMSE 0.518362 RMSE 1.021363<br />
test(['COX6C','COX7B','COX7C','COX6B1','COX6A1','COX5A'])<br />
test(['RAD21','STAG1','STAG2','SMC3','SMC1A'])<br />
test(['EXT1','EXT2','OSTF1','KIF2C'])<br />
KNN, RF 다 의미 없다. <br />
test(['NDRG1','ANXA5','CNDP2','MAOA','NDRG3','NDRG4'])<br />
===  KNN & many genes - one target ===== <br />
NDRG1_protein :: Pearson 0.438434 NRMSE 0.348972 RMSE 0.647501<br />
ANXA5_protein :: Pearson 0.376164 NRMSE 0.355647 RMSE 0.275991<br />
CNDP2_protein :: Pearson 0.409832 NRMSE 0.293390 RMSE 0.204916<br />
MAOA_protein :: Pearson 0.324928 NRMSE 0.407290 RMSE 0.987109<br />
NDRG3_protein :: Pearson 0.421845 NRMSE 0.324183 RMSE 0.228089<br />
NDRG4_protein :: Pearson 0.419064 NRMSE 0.322808 RMSE 1.000689<br />
===  RAND FOREST & many genes - one target ===== <br />
NDRG1_protein :: Pearson 0.418633 NRMSE 0.360345 RMSE 0.639398<br />
ANXA5_protein :: Pearson 0.385741 NRMSE 0.331285 RMSE 0.280445<br />
CNDP2_protein :: Pearson 0.409135 NRMSE 0.312275 RMSE 0.251313<br />
MAOA_protein :: Pearson 0.413136 NRMSE 0.421671 RMSE 0.942804<br />
NDRG3_protein :: Pearson 0.404348 NRMSE 0.310548 RMSE 0.206332<br />
NDRG4_protein :: Pearson 0.412978 NRMSE 0.386460 RMSE 1.017523<br />


## Gene group의 cna, ran-> Gene group의 proteins & without Patients

### selected_genes = ['PIK3CA', 'TP53', 'CDH1','GATA3', 'MAP3K1','SYNE1','MYC',"RAD21","EXT1","CCND1","NDRG1","COX6C"](breast cancer에서 보편적으로(?) mutated 되는 gene 상위 10개 + breast cancer에서 CNA gene 상위 10개) <br />
> test(selected_genes)<br />
===  KNN & many genes - many targets ===== <br />
PIK3CA_protein :: Pearson 0.021357 NRMSE 0.490133 RMSE 0.558181<br />
TP53_protein :: Pearson 0.359139 NRMSE 0.856481 RMSE 0.441347<br />
CDH1_protein :: Pearson 0.188185 NRMSE 1.066310 RMSE 0.329619<br />
**GATA3_protein :: Pearson 0.511343 NRMSE 0.821076 RMSE 0.474960<br />**
MAP3K1_protein :: Pearson 0.117077 NRMSE 0.500737 RMSE 0.437760<br />
**SYNE1_protein :: Pearson 0.530228 NRMSE 0.444989 RMSE 0.253727<br />**
MYC_protein :: Pearson 0.004769 NRMSE 0.599454 RMSE 0.873369<br />
**RAD21_protein :: Pearson 0.571580 NRMSE 0.539732 RMSE 0.241889<br />**
EXT1_protein :: Pearson 0.238932 NRMSE 0.969411 RMSE 0.309377<br />
**CCND1_protein :: Pearson 0.578985 NRMSE 0.450152 RMSE 0.434257<br />**
**NDRG1_protein :: Pearson 0.540050 NRMSE 0.320306 RMSE 0.167461<br />**
COX6C_protein :: Pearson 0.163682 NRMSE 0.763394 RMSE 0.486493<br /><br />
===  RAND FOREST & many genes - many targets ===== <br />
PIK3CA_protein :: Pearson 0.034551 NRMSE 0.510231 RMSE 0.592209<br />
TP53_protein :: Pearson 0.244014 NRMSE 0.898120 RMSE 0.301352<br />
CDH1_protein :: Pearson 0.403086 NRMSE 1.020351 RMSE 0.359003<br />
GATA3_protein :: Pearson 0.337533 NRMSE 0.910404 RMSE 0.581308<br />
MAP3K1_protein :: Pearson 0.054299 NRMSE 0.503061 RMSE 0.476152<br />
**SYNE1_protein :: Pearson 0.572682 NRMSE 0.367352 RMSE 0.237129<br />**
MYC_protein :: Pearson 0.244390 NRMSE 0.585563 RMSE 0.805204<br />
**RAD21_protein :: Pearson 0.591345 NRMSE 0.531820 RMSE 0.237654<br />**
EXT1_protein :: Pearson 0.246620 NRMSE 1.035402 RMSE 0.377648<br />
CCND1_protein :: Pearson 0.454069 NRMSE 0.472608 RMSE 0.387100<br />
**NDRG1_protein :: Pearson 0.558092 NRMSE 0.321741 RMSE 0.140146<br />**
COX6C_protein :: Pearson -0.120754 NRMSE 0.918558 RMSE 0.673744<br />

> result 

### 와 위의 각각 gene의 coexpressed genes들 

> selected_genes = ['PIK3CA','APPL1','PIK3R3','PIK3R1','PIK3R2']<br />
===  KNN & many genes - many targets ===== <br />
PIK3CA_protein :: Pearson 0.295192 NRMSE 0.250007 RMSE 0.392369<br />
APPL1_protein :: Pearson 0.346839 NRMSE 0.212703 RMSE 0.145085<br />
PIK3R3_protein :: Pearson 0.316508 NRMSE 0.283556 RMSE 0.687394<br />
PIK3R1_protein :: Pearson 0.285086 NRMSE 0.264618 RMSE 0.305089<br />
PIK3R2_protein :: Pearson 0.393677 NRMSE 0.274610 RMSE 0.194916<br />
===  RAND FOREST & many genes - many targets ===== <br />
PIK3CA_protein :: Pearson 0.315859 NRMSE 0.258546 RMSE 0.407205<br />
APPL1_protein :: Pearson 0.356193 NRMSE 0.210336 RMSE 0.151993<br />
PIK3R3_protein :: Pearson 0.281701 NRMSE 0.278822 RMSE 0.748147<br />
PIK3R1_protein :: Pearson 0.275095 NRMSE 0.251743 RMSE 0.285404<br />
PIK3R2_protein :: Pearson 0.294378 NRMSE 0.272865 RMSE 0.210808<br />

> selected_genes = ['TP53','RFWD2','MYB','MDM2','MDM4','PML']<br />
===  KNN & many genes - many targets ===== <br />
TP53_protein :: Pearson 0.245299 NRMSE 0.726424 RMSE 0.529355<br />
RFWD2_protein :: Pearson 0.077252 NRMSE 0.900958 RMSE 0.513614<br />
MYB_protein :: Pearson 0.113180 NRMSE 1.120174 RMSE 0.753652<br />
MDM2_protein :: Pearson nan NRMSE 0.747784 RMSE 0.655689<br />
MDM4_protein :: Pearson nan NRMSE 0.738586 RMSE 0.727081<br />
**PML_protein :: Pearson 0.545317 NRMSE 0.763174 RMSE 0.481400<br />**
===  RAND FOREST & many genes - many targets ===== 
TP53_protein :: Pearson 0.305609 NRMSE 0.689293 RMSE 0.605724<br />
RFWD2_protein :: Pearson nan NRMSE 0.895972 RMSE 0.438777<br />
MYB_protein :: Pearson nan NRMSE 0.786251 RMSE 0.471649<br />
MDM2_protein :: Pearson nan NRMSE 0.963215 RMSE 0.492169<br />
**MDM4_protein :: Pearson 0.529431 NRMSE 0.888999 RMSE 0.737629<br />**
**PML_protein :: Pearson 0.501597 NRMSE 0.784990 RMSE 0.441004<br />**


> test(['CDH1','EGFR','PTPRM','CTNNB1'])<br />
===  KNN & many genes - many targets ===== <br />
CDH1_protein :: Pearson 0.342220 NRMSE 0.230645 RMSE 0.426113<br />
EGFR_protein :: Pearson 0.352979 NRMSE 0.198877 RMSE 0.384185<br />
PTPRM_protein :: Pearson 0.220877 NRMSE 0.276784 RMSE 0.389000<br />
CTNNB1_protein :: Pearson 0.377583 NRMSE 0.251413 RMSE 0.358249<br />
===  RAND FOREST & many genes - many targets ===== <br />
CDH1_protein :: Pearson 0.304236 NRMSE 0.226933 RMSE 0.421436<br />
EGFR_protein :: Pearson 0.363277 NRMSE 0.197948 RMSE 0.403434<br />
PTPRM_protein :: Pearson 0.340351 NRMSE 0.263814 RMSE 0.365032<br />
CTNNB1_protein :: Pearson 0.362025 NRMSE 0.259755 RMSE 0.353611<br />


> test(['GATA3','NR2F2','JUNB'])<br />
===  KNN & many genes - many targets ===== <br />
GATA3_protein :: Pearson 0.402275 NRMSE 0.173339 RMSE 0.495122<br />
NR2F2_protein :: Pearson 0.280912 NRMSE 0.250378 RMSE 0.557569<br />
JUNB_protein :: Pearson 0.305010 NRMSE 0.244929 RMSE 0.409004<br />
===  RAND FOREST & many genes - many targets ===== <br />
GATA3_protein :: Pearson 0.402456 NRMSE 0.171913 RMSE 0.493216<br />
NR2F2_protein :: Pearson 0.315476 NRMSE 0.259502 RMSE 0.576290<br />
JUNB_protein :: Pearson 0.292044 NRMSE 0.239085 RMSE 0.424279<br />

> test(['MAP3K1','HRAS','MAP2K4','CDC42'])<br />
===  KNN & many genes - many targets ===== <br />
MAP3K1_protein :: Pearson 0.325907 NRMSE 0.269974 RMSE 0.297664<br />
HRAS_protein :: Pearson 0.152295 NRMSE 0.314609 RMSE 0.435493<br />
MAP2K4_protein :: Pearson 0.328846 NRMSE 0.214620 RMSE 0.240641<br />
CDC42_protein :: Pearson 0.298233 NRMSE 0.326816 RMSE 0.298013<br />
===  RAND FOREST & many genes - many targets ===== <br />
MAP3K1_protein :: Pearson 0.436967 NRMSE 0.271347 RMSE 0.324821<br />
HRAS_protein :: Pearson 0.163490 NRMSE 0.319587 RMSE 0.474712<br />
MAP2K4_protein :: Pearson 0.318040 NRMSE 0.224707 RMSE 0.267811<br />
CDC42_protein :: Pearson 0.307077 NRMSE 0.310253 RMSE 0.282485<br />

> test(['SYNE1','SUN1','SUN2','SYNE2','NDE1','TERF2'])<br />
===  KNN & many genes - many targets ===== <br />
SYNE1_protein :: Pearson 0.367240 NRMSE 0.256664 RMSE 0.283164<br />
SUN1_protein :: Pearson 0.288810 NRMSE 0.238060 RMSE 0.292109<br />
SUN2_protein :: Pearson 0.275829 NRMSE 0.229330 RMSE 0.327175<br />
SYNE2_protein :: Pearson 0.269924 NRMSE 0.226640 RMSE 0.224106<br />
NDE1_protein :: Pearson -0.000998 NRMSE 0.268287 RMSE 0.210273<br />
TERF2_protein :: Pearson 0.261608 NRMSE 0.236039 RMSE 0.185017<br />
===  RAND FOREST & many genes - many targets ===== <br />
SYNE1_protein :: Pearson 0.384348 NRMSE 0.250693 RMSE 0.286315<br />
SUN1_protein :: Pearson 0.293224 NRMSE 0.245209 RMSE 0.322194<br />
SUN2_protein :: Pearson 0.265878 NRMSE 0.241109 RMSE 0.346258<br />
SYNE2_protein :: Pearson 0.298249 NRMSE 0.235633 RMSE 0.221329<br />
NDE1_protein :: Pearson 0.173847 NRMSE 0.252238 RMSE 0.192112<br />
TERF2_protein :: Pearson 0.267777 NRMSE 0.230958 RMSE 0.188074<br />


> test(['MYC','MAX','BCAT1','DDX18','MINA','ETV3'])<br />
===  KNN & many genes - many targets ===== <br />
MYC_protein :: Pearson 0.461934 NRMSE 0.431435 RMSE 0.355389<br />
MAX_protein :: Pearson 0.336640 NRMSE 0.446752 RMSE 0.635758<br />
BCAT1_protein :: Pearson 0.282328 NRMSE 0.487352 RMSE 0.820883<br />
DDX18_protein :: Pearson 0.412882 NRMSE 0.457986 RMSE 0.164737<br />
MINA_protein :: Pearson 0.474413 NRMSE 0.289287 RMSE 0.205755<br />
ETV3_protein :: Pearson 0.353176 NRMSE 0.579114 RMSE 1.002703<br />
===  RAND FOREST & many genes - many targets ===== 
MYC_protein :: Pearson 0.470883 NRMSE 0.418456 RMSE 0.420960<br />
MAX_protein :: Pearson 0.257421 NRMSE 0.439463 RMSE 0.583720<br />
BCAT1_protein :: Pearson 0.167016 NRMSE 0.532481 RMSE 0.805335<br />
DDX18_protein :: Pearson 0.475427 NRMSE 0.392901 RMSE 0.154687<br />
MINA_protein :: Pearson 0.476811 NRMSE 0.283611 RMSE 0.136896<br />
ETV3_protein :: Pearson 0.316908 NRMSE 0.501366 RMSE 0.962614<br />


> test(['COX6C','COX7B','COX7C','COX6B1','COX6A1','COX5A'])<br />
KNN : from 0.25-0.42<br />
RF : from 0.19-0.36 

> test(['RAD21','STAG1','STAG2','SMC3','SMC1A'])<br />
KNN : from 0.25-0.32<br />
RF : from 0.28-0.33 

> test(['EXT1','EXT2','OSTF1','KIF2C'])<br />
KNN : from 0.18-0.36<br />
RF : from 0.25-0.34 

> test(['CCND1','CDK4','RB1','TFDP1','CDK6'])<br />
KNN : 거의 0.3<br />
RF : from 0.14-0.35 

> test(['NDRG1','ANXA5','CNDP2','MAOA','NDRG3','NDRG4'])<br />
KNN : 거의 0.4이상 <br />
RF : from 0.25-0.42 


## Gene group의 cna, ran-> Gene group의 proteins & WITH Patients

### selected_genes = ['PIK3CA', 'TP53', 'CDH1','GATA3', 'MAP3K1','SYNE1','MYC',"RAD21","EXT1","CCND1","NDRG1","COX6C"](breast cancer에서 보편적으로(?) mutated 되는 gene 상위 10개 + breast cancer에서 CNA gene 상위 10개) <br />
> ===  KNN & many genes - many targets ===== <br />
PIK3CA_protein :: Pearson -0.044027 NRMSE 0.566810 RMSE 0.630281<br />
TP53_protein :: Pearson 0.216574 NRMSE 0.838293 RMSE 0.448913<br />
CDH1_protein :: Pearson 0.340320 NRMSE 1.147192 RMSE 0.453876<br />
GATA3_protein :: Pearson 0.545411 NRMSE 0.833586 RMSE 0.439437<br />
MAP3K1_protein :: Pearson 0.252824 NRMSE 0.593621 RMSE 0.450386<br />
SYNE1_protein :: Pearson 0.549092 NRMSE 0.400339 RMSE 0.227397<br />
MYC_protein :: Pearson 0.125098 NRMSE 0.662568 RMSE 0.901312<br />
RAD21_protein :: Pearson 0.382892 NRMSE 0.588121 RMSE 0.222409<br />
EXT1_protein :: Pearson 0.166401 NRMSE 0.934800 RMSE 0.295969<br />
CCND1_protein :: Pearson 0.431973 NRMSE 0.346127 RMSE 0.226156<br />
NDRG1_protein :: Pearson 0.548727 NRMSE 0.283054 RMSE 0.208426<br />
COX6C_protein :: Pearson 0.252356 NRMSE 0.762768 RMSE 0.514868<br />
===  RAND FOREST & many genes - many targets ===== <br />
PIK3CA_protein :: Pearson -0.207905 NRMSE 0.546960 RMSE 0.618562<br />
TP53_protein :: Pearson 0.179235 NRMSE 0.976713 RMSE 0.483544<br />
CDH1_protein :: Pearson 0.186863 NRMSE 0.923664 RMSE 0.204468<br />
GATA3_protei :: Pearson 0.446178 NRMSE 0.841783 RMSE 0.513931<br />
MAP3K1_protein :: Pearson 0.272465 NRMSE 0.493219 RMSE 0.462699<br />
SYNE1_protein :: Pearson 0.590881 NRMSE 0.388465 RMSE 0.168017<br />
MYC_protein :: Pearson -0.027278 NRMSE 0.633882 RMSE 0.988487<br />
RAD21_protein :: Pearson 0.546507 NRMSE 0.578021 RMSE 0.217783<br />
EXT1_protein :: Pearson 0.338952 NRMSE 0.985463 RMSE 0.327217<br />
CCND1_protein :: Pearson 0.492035 NRMSE 0.480030 RMSE 0.363063<br />
NDRG1_protein :: Pearson 0.551133 NRMSE 0.347397 RMSE 0.169371<br />
COX6C_protein :: Pearson -0.150397 NRMSE 0.859215 RMSE 0.708306<br />


### 와 위의 각각 gene의 coexpressed genes들 

> test(['PIK3CA', 'APPL1', 'PIK3R3', 'PIK3R1' ,'PIK3R2’]) <br />
test(['TP53','RFWD2','MYB','MDM2','MDM4','PML']) <br />
test(['CDH1','EGFR','PTPRM','CTNNB1']) <br />
test(['GATA3','NR2F2','JUNB'])  가타3만 영쩜사  <br />
test(['MAP3K1','HRAS','MAP2K4','CDC42'])  <br />
test(['SYNE1','SUN1','SUN2','SYNE2','NDE1','TERF2’]) <br />
KNN, RF 다 의미 없다. <br />
test(['MYC','MAX','BCAT1','DDX18','MINA','ETV3']) KNN 0.3근처…  <br />
===  RAND FOREST & many genes - many targets ===== <br />
MYC_protein :: Pearson 0.458622 NRMSE 0.419374 RMSE 0.338492<br />
MAX_protein :: Pearson 0.470027 NRMSE 0.480303 RMSE 0.583425<br />
BCAT1_protein :: Pearson 0.262970 NRMSE 0.470450 RMSE 0.768128<br />
DDX18_protein :: Pearson 0.459660 NRMSE 0.410337 RMSE 0.217280<br />
MINA_protein :: Pearson 0.473134 NRMSE 0.285873 RMSE 0.137461<br />
ETV3_protein :: Pearson 0.357205 NRMSE 0.601453 RMSE 1.039812<br />
test(['COX6C','COX7B','COX7C','COX6B1','COX6A1','COX5A'])  <br />
test(['RAD21','STAG1','STAG2','SMC3','SMC1A'])  <br />
test(['EXT1','EXT2','OSTF1','KIF2C’]) <br />
test(['CCND1','CDK4','RB1','TFDP1','CDK6’]) <br />
test(['NDRG1','ANXA5','CNDP2','MAOA','NDRG3','NDRG4'])  <br />
KNN, RF 다 의미 없다. <br /> 
===  KNN & many genes - many targets ===== <br />
PIK3CA_protein :: Pearson -0.044027 NRMSE 0.566810 RMSE 0.630281<br />
TP53_protein :: Pearson 0.216574 NRMSE 0.838293 RMSE 0.448913<br />
CDH1_protein :: Pearson 0.340320 NRMSE 1.147192 RMSE 0.453876<br />
GATA3_protein :: Pearson 0.545411 NRMSE 0.833586 RMSE 0.439437<br />
MAP3K1_protein :: Pearson 0.252824 NRMSE 0.593621 RMSE 0.450386<br />
SYNE1_protein :: Pearson 0.549092 NRMSE 0.400339 RMSE 0.227397<br />
MYC_protein :: Pearson 0.125098 NRMSE 0.662568 RMSE 0.901312<br />
RAD21_protein :: Pearson 0.382892 NRMSE 0.588121 RMSE 0.222409<br />
EXT1_protein :: Pearson 0.166401 NRMSE 0.934800 RMSE 0.295969<br />
CCND1_protein :: Pearson 0.431973 NRMSE 0.346127 RMSE 0.226156<br />
NDRG1_protein :: Pearson 0.548727 NRMSE 0.283054 RMSE 0.208426<br />
COX6C_protein :: Pearson 0.252356 NRMSE 0.762768 RMSE 0.514868<br />
===  RAND FOREST & many genes - many targets ===== <br />
PIK3CA_protein :: Pearson -0.207905 NRMSE 0.546960 RMSE 0.618562<br />
TP53_protein :: Pearson 0.179235 NRMSE 0.976713 RMSE 0.483544<br />
CDH1_protein :: Pearson 0.186863 NRMSE 0.923664 RMSE 0.204468<br />
GATA3_protei :: Pearson 0.446178 NRMSE 0.841783 RMSE 0.513931<br />
MAP3K1_protein :: Pearson 0.272465 NRMSE 0.493219 RMSE 0.462699<br />
SYNE1_protein :: Pearson 0.590881 NRMSE 0.388465 RMSE 0.168017<br />
MYC_protein :: Pearson -0.027278 NRMSE 0.633882 RMSE 0.988487<br />
RAD21_protein :: Pearson 0.546507 NRMSE 0.578021 RMSE 0.217783<br />
EXT1_protein :: Pearson 0.338952 NRMSE 0.985463 RMSE 0.327217<br />
CCND1_protein :: Pearson 0.492035 NRMSE 0.480030 RMSE 0.363063<br />
NDRG1_protein :: Pearson 0.551133 NRMSE 0.347397 RMSE 0.169371<br />
COX6C_protein :: Pearson -0.150397 NRMSE 0.859215 RMSE 0.708306<br />