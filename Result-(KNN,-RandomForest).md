# 0. 해야할 것 
- GO term 적용
- Pearson, RMSE mean 값 

# 1. Test gene set구성 
 * Regression model을 KNN을 쓴 것과 RandomForest를 쓴 것

 * target protein이 있는 것과 없는 것 
   : 인풋은 유전자의 list이고 그 각각의 프로틴을 모두 predict 한 것과 그 gene list중 한 gene에 대한 protein을 target으로 정하고 target이 아닌 gene의 protein은 학습을 위한 feature로 들어가는 것 두 경우가 있습니다.

 * 인풋 gene list의 구성이 
    - breast cancer에서 보편적으로(?) mutated 되는 gene 상위 10개 + breast cancer에서 CNA gene 상위 10개 
    (['PIK3CA', 'TP53', 'CDH1','GATA3', 'MAP3K1', 'SYNE1','MYC',"RAD21","EXT1","CCND1","NDRG1","COX6C"])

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

### 환자 데이터 넣지 않았을 때 

* selected_genes = ['PIK3CA', 'TP53', 'CDH1','GATA3', 'MAP3K1', 'SYNE1','MYC',"RAD21","EXT1","CCND1","NDRG1","COX6C"]
> <br />===  KNN & one gene - one target =====<br />
PIK3CA_protein :: Pearson 0.316488 NRMSE 0.281084 RMSE 0.325530 <br />
** Pearson Mean val :: 0.316488 <br />
** RMSE Mean val :: 0.338770 <br />
TP53_protein :: Pearson 0.298105 NRMSE 0.297721 RMSE 0.645759 <br />
** Pearson Mean val :: 0.298105 <br />
** RMSE Mean val :: 0.736028 <br />
CDH1_protein :: Pearson 0.339575 NRMSE 0.222636 RMSE 0.608194 <br />
** Pearson Mean val :: 0.339575 <br />
** RMSE Mean val :: 0.439813 <br />
GATA3_protein :: Pearson 0.419895 NRMSE 0.160443 RMSE 0.445869 <br />
** Pearson Mean val :: 0.419895 <br />
** RMSE Mean val :: 0.352234 <br />
MAP3K1_protein :: Pearson 0.290790 NRMSE 0.233507 RMSE 0.410016 <br />
** Pearson Mean val :: 0.290790 <br />
** RMSE Mean val :: 0.350647 <br />
SYNE1_protein :: Pearson 0.292873 NRMSE 0.255130 RMSE 0.338647 <br />
** Pearson Mean val :: 0.292873 <br />
** RMSE Mean val :: 0.272803 <br />
MYC_protein :: Pearson 0.421246 NRMSE 0.480463 RMSE 0.661161 <br />
** Pearson Mean val :: 0.421246 <br />
** RMSE Mean val :: 0.707109 <br />
RAD21_protein :: Pearson 0.279679 NRMSE 0.286334 RMSE 0.151815 <br />
** Pearson Mean val :: 0.279679 <br />
** RMSE Mean val :: 0.181560 <br />
EXT1_protein :: Pearson 0.348497 NRMSE 0.317905 RMSE 0.482415 <br />
** Pearson Mean val :: 0.348497 <br />
** RMSE Mean val :: 0.451114 <br />
CCND1_protein :: Pearson 0.366795 NRMSE 0.176476 RMSE 0.433883 <br />
** Pearson Mean val :: 0.366795 <br />
** RMSE Mean val :: 0.433649 <br />
NDRG1_protein :: Pearson 0.309548 NRMSE 0.265230 RMSE 0.458493 <br />
** Pearson Mean val :: 0.309548 <br />
** RMSE Mean val :: 0.477938 <br />
COX6C_protein :: Pearson 0.372486 NRMSE 0.282806 RMSE 0.512289 <br />
** Pearson Mean val :: 0.372486 <br />
** RMSE Mean val :: 0.557787 <br />
<br />===  KNN & many genes - one target ===== <br />
PIK3CA_protein :: Pearson 0.562459 NRMSE 0.397246 RMSE 0.381903 <br />
** Pearson Mean val :: 0.562459 <br />
** RMSE Mean val :: 0.372304 <br />
TP53_protein :: Pearson -0.079186 NRMSE 1.159439 RMSE 0.495174 <br />
** Pearson Mean val :: -0.079186 <br />
** RMSE Mean val :: 0.755931 <br />
CDH1_protein :: Pearson 0.331199 NRMSE 0.982320 RMSE 0.274750 <br />
** Pearson Mean val :: 0.331199 <br />
** RMSE Mean val :: 0.443669 <br />
GATA3_protein :: Pearson 0.537820 NRMSE 0.777609 RMSE 0.421039 <br />
** Pearson Mean val :: 0.537820 <br />
** RMSE Mean val :: 0.530362 <br />
MAP3K1_protein :: Pearson 0.047330 NRMSE 0.539591 RMSE 0.416569 <br />
** Pearson Mean val :: 0.047330 <br />
** RMSE Mean val :: 0.285053 <br />
SYNE1_protein :: Pearson 0.477427 NRMSE 0.372827 RMSE 0.279548 <br />
** Pearson Mean val :: 0.477427 <br />
** RMSE Mean val :: 0.258228 <br />
MYC_protein :: Pearson 0.402208 NRMSE 0.632252 RMSE 0.878197 <br />
** Pearson Mean val :: 0.402208 <br />
** RMSE Mean val :: 0.753648 <br />
RAD21_protein :: Pearson 0.350615 NRMSE 0.627271 RMSE 0.275224 <br />
** Pearson Mean val :: 0.350615 <br />
** RMSE Mean val :: 0.203901 <br />
EXT1_protein :: Pearson 0.372334 NRMSE 0.845277 RMSE 0.249827 <br />
** Pearson Mean val :: 0.372334 <br />
** RMSE Mean val :: 0.414868 <br />
CCND1_protein :: Pearson 0.178052 NRMSE 0.498831 RMSE 0.443841 <br />
** Pearson Mean val :: 0.178052 <br />
** RMSE Mean val :: 0.435300 <br />
NDRG1_protein :: Pearson 0.579497 NRMSE 0.327293 RMSE 0.216544 <br />
** Pearson Mean val :: 0.579497 <br />
** RMSE Mean val :: 0.362428 <br />
COX6C_protein :: Pearson 0.293039 NRMSE 0.800077 RMSE 0.630614 <br />
** Pearson Mean val :: 0.293039 <br />
** RMSE Mean val :: 0.851237 <br />
<br />===  KNN & many genes - many targets =====<br />
PIK3CA_protein :: Pearson -0.239538 NRMSE 0.523730 RMSE 0.550695 <br />
TP53_protein :: Pearson 0.070962 NRMSE 0.845160 RMSE 0.544901 <br />
CDH1_protein :: Pearson 0.150844 NRMSE 1.015948 RMSE 0.246181 <br />
GATA3_protein :: Pearson 0.135469 NRMSE 1.024243 RMSE 0.624390 <br />
MAP3K1_protein :: Pearson -0.118270 NRMSE 0.496191 RMSE 0.426419 <br />
SYNE1_protein :: Pearson 0.577385 NRMSE 0.399885 RMSE 0.183366 <br />
MYC_protein :: Pearson -0.047651 NRMSE 0.689949 RMSE 0.885896 <br />
RAD21_protein :: Pearson 0.575369 NRMSE 0.558727 RMSE 0.240017 <br />
EXT1_protein :: Pearson -0.060267 NRMSE 0.944991 RMSE 0.264090 <br />
CCND1_protein :: Pearson 0.478689 NRMSE 0.439608 RMSE 0.416436 <br />
NDRG1_protein :: Pearson 0.567277 NRMSE 0.300145 RMSE 0.184365 <br />
COX6C_protein :: Pearson 0.039184 NRMSE 0.852005 RMSE 0.710585 <br />
** Pearson Mean val :: 0.177454 <br />
** RMSE Mean val :: 0.495011<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
PIK3CA_protein :: Pearson 0.343115 NRMSE 0.287163 RMSE 0.359177 <br />
** Pearson Mean val :: 0.343115 <br />
** RMSE Mean val :: 0.345675 <br />
TP53_protein :: Pearson 0.296712 NRMSE 0.307043 RMSE 0.719534 <br />
** Pearson Mean val :: 0.296712 <br />
** RMSE Mean val :: 0.756160 <br />
CDH1_protein :: Pearson 0.355366 NRMSE 0.211646 RMSE 0.559567 <br />
** Pearson Mean val :: 0.355366 <br />
** RMSE Mean val :: 0.418191 <br />
GATA3_protein :: Pearson 0.417740 NRMSE 0.162012 RMSE 0.478833 <br />
** Pearson Mean val :: 0.417740 <br />
** RMSE Mean val :: 0.358229 <br />
MAP3K1_protein :: Pearson 0.319368 NRMSE 0.238172 RMSE 0.424710 <br />
** Pearson Mean val :: 0.319368 <br />
** RMSE Mean val :: 0.357432 <br />
SYNE1_protein :: Pearson 0.325426 NRMSE 0.241396 RMSE 0.312634 <br />
** Pearson Mean val :: 0.325426 <br />
** RMSE Mean val :: 0.258824 <br />
MYC_protein :: Pearson 0.472205 NRMSE 0.474372 RMSE 0.614446 <br />
** Pearson Mean val :: 0.472205 <br />
** RMSE Mean val :: 0.700194 <br />
RAD21_protein :: Pearson 0.282550 NRMSE 0.291396 RMSE 0.164697 <br />
** Pearson Mean val :: 0.282550 <br />
** RMSE Mean val :: 0.184314 <br />
EXT1_protein :: Pearson 0.346291 NRMSE 0.334323 RMSE 0.508078 <br />
** Pearson Mean val :: 0.346291 <br />
** RMSE Mean val :: 0.471393 <br />
CCND1_protein :: Pearson 0.386931 NRMSE 0.163749 RMSE 0.387536 <br />
** Pearson Mean val :: 0.386931 <br />
** RMSE Mean val :: 0.404185 <br />
NDRG1_protein :: Pearson 0.313566 NRMSE 0.269235 RMSE 0.463898 <br />
** Pearson Mean val :: 0.313566 <br />
** RMSE Mean val :: 0.484930 <br />
COX6C_protein :: Pearson 0.305776 NRMSE 0.288321 RMSE 0.533974 <br />
** Pearson Mean val :: 0.305776 <br />
** RMSE Mean val :: 0.567650 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
PIK3CA_protein :: Pearson 0.255159 NRMSE 0.449679 RMSE 0.480011 <br />
** Pearson Mean val :: 0.255159 <br />
** RMSE Mean val :: 0.423186 <br />
TP53_protein :: Pearson 0.153819 NRMSE 1.128641 RMSE 0.458044 <br />
** Pearson Mean val :: 0.153819 <br />
** RMSE Mean val :: 0.726908 <br />
CDH1_protein :: Pearson 0.148944 NRMSE 0.902861 RMSE 0.187373 <br />
** Pearson Mean val :: 0.148944 <br />
** RMSE Mean val :: 0.418730 <br />
GATA3_protein :: Pearson 0.470330 NRMSE 0.814798 RMSE 0.402110 <br />
** Pearson Mean val :: 0.470330 <br />
** RMSE Mean val :: 0.551756 <br />
MAP3K1_protein :: Pearson 0.343145 NRMSE 0.500789 RMSE 0.417058 <br />
** Pearson Mean val :: 0.343145 <br />
** RMSE Mean val :: 0.271331 <br />
SYNE1_protein :: Pearson 0.363033 NRMSE 0.431126 RMSE 0.250291 <br />
** Pearson Mean val :: 0.363033 <br />
** RMSE Mean val :: 0.289038 <br />
MYC_protein :: Pearson 0.182189 NRMSE 0.586536 RMSE 0.808854 <br />
** Pearson Mean val :: 0.182189 <br />
** RMSE Mean val :: 0.705646 <br />
RAD21_protein :: Pearson 0.434477 NRMSE 0.708519 RMSE 0.258323 <br />
** Pearson Mean val :: 0.434477 <br />
** RMSE Mean val :: 0.224062 <br />
EXT1_protein :: Pearson 0.331502 NRMSE 1.009281 RMSE 0.316713 <br />
** Pearson Mean val :: 0.331502 <br />
** RMSE Mean val :: 0.476493 <br />
CCND1_protein :: Pearson 0.579237 NRMSE 0.448465 RMSE 0.349933 <br />
** Pearson Mean val :: 0.579237 <br />
** RMSE Mean val :: 0.380054 <br />
NDRG1_protein :: Pearson 0.536146 NRMSE 0.366761 RMSE 0.166879 <br />
** Pearson Mean val :: 0.536146 <br />
** RMSE Mean val :: 0.383852 <br />
COX6C_protein :: Pearson -0.015590 NRMSE 0.861029 RMSE 0.878518 <br />
** Pearson Mean val :: -0.015590 <br />
** RMSE Mean val :: 0.904209 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
PIK3CA_protein :: Pearson 0.125330 NRMSE 0.488206 RMSE 0.533128 <br />
TP53_protein :: Pearson 0.185748 NRMSE 0.818205 RMSE 0.425808 <br />
CDH1_protein :: Pearson 0.211000 NRMSE 1.109004 RMSE 0.400698 <br />
GATA3_protein :: Pearson 0.436143 NRMSE 0.932193 RMSE 0.474744 <br />
MAP3K1_protein :: Pearson -0.055154 NRMSE 0.547008 RMSE 0.458812 <br />
SYNE1_protein :: Pearson 0.399689 NRMSE 0.463996 RMSE 0.273974 <br />
MYC_protein :: Pearson 0.284214 NRMSE 0.574784 RMSE 0.758618 <br />
RAD21_protein :: Pearson 0.576195 NRMSE 0.631923 RMSE 0.240757 <br />
EXT1_protein :: Pearson 0.114609 NRMSE 0.897448 RMSE 0.213402 <br />
CCND1_protein :: Pearson 0.521052 NRMSE 0.478551 RMSE 0.395317 <br />
NDRG1_protein :: Pearson 0.574426 NRMSE 0.307579 RMSE 0.136291 <br />
COX6C_protein :: Pearson 0.036811 NRMSE 0.903239 RMSE 0.551457 <br />
** Pearson Mean val :: 0.284172 <br />
** RMSE Mean val :: 0.485491<br />

* selected_genes = ['PIK3CA','APPL1','PIK3R3','PIK3R1','PIK3R2']
> <br />===  KNN & one gene - one target =====<br />
PIK3CA_protein :: Pearson 0.289989 NRMSE 0.271471 RMSE 0.287509 <br />
** Pearson Mean val :: 0.289989 <br />
** RMSE Mean val :: 0.329633 <br />
APPL1_protein :: Pearson 0.291711 NRMSE 0.232198 RMSE 0.223711 <br />
** Pearson Mean val :: 0.291711 <br />
** RMSE Mean val :: 0.221418 <br />
PIK3R3_protein :: Pearson 0.346062 NRMSE 0.375426 RMSE 0.754801 <br />
** Pearson Mean val :: 0.346062 <br />
** RMSE Mean val :: 0.622311 <br />
PIK3R1_protein :: Pearson 0.269484 NRMSE 0.265699 RMSE 0.257887 <br />
** Pearson Mean val :: 0.269484 <br />
** RMSE Mean val :: 0.261771 <br />
PIK3R2_protein :: Pearson 0.340822 NRMSE 0.272669 RMSE 0.250671 <br />
** Pearson Mean val :: 0.340822 <br />
** RMSE Mean val :: 0.233873 <br />
<br />===  KNN & many genes - one target ===== <br />
PIK3CA_protein :: Pearson 0.332547 NRMSE 0.308809 RMSE 0.388578 <br />
** Pearson Mean val :: 0.332547 <br />
** RMSE Mean val :: 0.305267 <br />
APPL1_protein :: Pearson 0.352355 NRMSE 0.244508 RMSE 0.172489 <br />
** Pearson Mean val :: 0.352355 <br />
** RMSE Mean val :: 0.184255 <br />
PIK3R3_protein :: Pearson 0.299166 NRMSE 0.300055 RMSE 0.779595 <br />
** Pearson Mean val :: 0.299166 <br />
** RMSE Mean val :: 0.518038 <br />
PIK3R1_protein :: Pearson 0.294834 NRMSE 0.248933 RMSE 0.268594 <br />
** Pearson Mean val :: 0.294834 <br />
** RMSE Mean val :: 0.231464 <br />
PIK3R2_protein :: Pearson 0.341603 NRMSE 0.313632 RMSE 0.181221 <br />
** Pearson Mean val :: 0.341603 <br />
** RMSE Mean val :: 0.197669 <br />
<br />===  KNN & many genes - many targets =====<br />
PIK3CA_protein :: Pearson 0.301058 NRMSE 0.292713 RMSE 0.404581 <br />
APPL1_protein :: Pearson 0.356472 NRMSE 0.248969 RMSE 0.145790 <br />
PIK3R3_protein :: Pearson 0.240153 NRMSE 0.286190 RMSE 0.735922 <br />
PIK3R1_protein :: Pearson 0.366423 NRMSE 0.283506 RMSE 0.272947 <br />
PIK3R2_protein :: Pearson 0.274433 NRMSE 0.290042 RMSE 0.157089 <br />
** Pearson Mean val :: 0.307708 <br />
** RMSE Mean val :: 0.284579<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
PIK3CA_protein :: Pearson 0.309142 NRMSE 0.279443 RMSE 0.328952 <br />
** Pearson Mean val :: 0.309142 <br />
** RMSE Mean val :: 0.335586 <br />
APPL1_protein :: Pearson 0.303558 NRMSE 0.226917 RMSE 0.212496 <br />
** Pearson Mean val :: 0.303558 <br />
** RMSE Mean val :: 0.217262 <br />
PIK3R3_protein :: Pearson 0.362477 NRMSE 0.365246 RMSE 0.797564 <br />
** Pearson Mean val :: 0.362477 <br />
** RMSE Mean val :: 0.611926 <br />
PIK3R1_protein :: Pearson 0.280451 NRMSE 0.268883 RMSE 0.256886 <br />
** Pearson Mean val :: 0.280451 <br />
** RMSE Mean val :: 0.263924 <br />
PIK3R2_protein :: Pearson 0.287606 NRMSE 0.271395 RMSE 0.257901 <br />
** Pearson Mean val :: 0.287606 <br />
** RMSE Mean val :: 0.232069 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
PIK3CA_protein :: Pearson 0.285068 NRMSE 0.299112 RMSE 0.383575 <br />
** Pearson Mean val :: 0.285068 <br />
** RMSE Mean val :: 0.292625 <br />
APPL1_protein :: Pearson 0.369282 NRMSE 0.233133 RMSE 0.147143 <br />
** Pearson Mean val :: 0.369282 <br />
** RMSE Mean val :: 0.178771 <br />
PIK3R3_protein :: Pearson 0.225745 NRMSE 0.285446 RMSE 0.792243 <br />
** Pearson Mean val :: 0.225745 <br />
** RMSE Mean val :: 0.502939 <br />
PIK3R1_protein :: Pearson 0.358859 NRMSE 0.258978 RMSE 0.292872 <br />
** Pearson Mean val :: 0.358859 <br />
** RMSE Mean val :: 0.243149 <br />
PIK3R2_protein :: Pearson 0.335905 NRMSE 0.285464 RMSE 0.152785 <br />
** Pearson Mean val :: 0.335905 <br />
** RMSE Mean val :: 0.180941 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
PIK3CA_protein :: Pearson 0.178899 NRMSE 0.287279 RMSE 0.362290 <br />
APPL1_protein :: Pearson 0.364156 NRMSE 0.241322 RMSE 0.129482 <br />
PIK3R3_protein :: Pearson 0.208265 NRMSE 0.289175 RMSE 0.712837 <br />
PIK3R1_protein :: Pearson 0.247648 NRMSE 0.283286 RMSE 0.314680 <br />
PIK3R2_protein :: Pearson 0.362198 NRMSE 0.295726 RMSE 0.172015 <br />
** Pearson Mean val :: 0.272233 <br />
** RMSE Mean val :: 0.283902<br />

* selected_genes = ['TP53','RFWD2','MYB','MDM2','MDM4','PML']
> <br />===  KNN & one gene - one target =====<br />
TP53_protein :: Pearson 0.324790 NRMSE 0.295764 RMSE 0.665108 <br />
** Pearson Mean val :: 0.324790 <br />
** RMSE Mean val :: 0.728668 <br />
RFWD2_protein :: Pearson 0.421955 NRMSE 0.312371 RMSE 0.312992 <br />
** Pearson Mean val :: 0.421955 <br />
** RMSE Mean val :: 0.321788 <br />
MYB_protein :: Pearson 0.314123 NRMSE 0.335584 RMSE 0.806953 <br />
** Pearson Mean val :: 0.314123 <br />
** RMSE Mean val :: 0.737396 <br />
MDM2_protein :: Pearson 0.251656 NRMSE 0.477435 RMSE 1.211865 <br />
** Pearson Mean val :: 0.251656 <br />
** RMSE Mean val :: 1.491023 <br />
MDM4_protein :: Pearson 0.286528 NRMSE 0.307195 RMSE 0.809445 <br />
** Pearson Mean val :: 0.286528 <br />
** RMSE Mean val :: 0.666474 <br />
PML_protein :: Pearson 0.323931 NRMSE 0.199563 RMSE 0.193644 <br />
** Pearson Mean val :: 0.323931 <br />
** RMSE Mean val :: 0.202591 <br />
<br />===  KNN & many genes - one target ===== <br />
TP53_protein :: Pearson 0.297052 NRMSE 0.714323 RMSE 0.790420 <br />
** Pearson Mean val :: 0.297052 <br />
** RMSE Mean val :: 1.000764 <br />
RFWD2_protein :: Pearson -0.076811 NRMSE 0.909037 RMSE 0.513847 <br />
** Pearson Mean val :: -0.076811 <br />
** RMSE Mean val :: 0.287690 <br />
MYB_protein :: Pearson -0.056135 NRMSE 0.944499 RMSE 0.459382 <br />
** Pearson Mean val :: -0.056135 <br />
** RMSE Mean val :: 0.939470 <br />
MDM2_protein :: Pearson 0.566223 NRMSE 0.851613 RMSE 0.407176 <br />
** Pearson Mean val :: 0.566223 <br />
** RMSE Mean val :: 1.154335 <br />
MDM4_protein :: Pearson 0.189458 NRMSE 0.679311 RMSE 0.654830 <br />
** Pearson Mean val :: 0.189458 <br />
** RMSE Mean val :: 0.370525 <br />
PML_protein :: Pearson 0.065190 NRMSE 0.920198 RMSE 0.452384 <br />
** Pearson Mean val :: 0.065190 <br />
** RMSE Mean val :: 0.406831 <br />
<br />===  KNN & many genes - many targets =====<br />
/usr/local/lib/python3.6/site-packages/scipy/stats/stats.py:3031: RuntimeWarning: invalid value encountered in double_scalars
  prob = _betai(0.5*df, 0.5, df/(df+t_squared))
TP53_protein :: Pearson 0.138977 NRMSE 0.706600 RMSE 0.689089 <br />
RFWD2_protein :: Pearson 0.247165 NRMSE 0.856737 RMSE 0.445155 <br />
MYB_protein :: Pearson nan NRMSE 0.902761 RMSE 0.419886 <br />
MDM2_protein :: Pearson 0.247693 NRMSE 0.894932 RMSE 0.488682 <br />
MDM4_protein :: Pearson nan NRMSE 0.772923 RMSE 0.815822 <br />
PML_protein :: Pearson 0.042732 NRMSE 0.891885 RMSE 0.495230 <br />
** Pearson Mean val :: nan <br />
** RMSE Mean val :: 0.689413<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
TP53_protein :: Pearson 0.324067 NRMSE 0.309710 RMSE 0.629192 <br />
** Pearson Mean val :: 0.324067 <br />
** RMSE Mean val :: 0.767961 <br />
RFWD2_protein :: Pearson 0.450200 NRMSE 0.301093 RMSE 0.297800 <br />
** Pearson Mean val :: 0.450200 <br />
** RMSE Mean val :: 0.310422 <br />
MYB_protein :: Pearson 0.327017 NRMSE 0.346372 RMSE 0.857953 <br />
** Pearson Mean val :: 0.327017 <br />
** RMSE Mean val :: 0.763218 <br />
MDM2_protein :: Pearson 0.236642 NRMSE 0.662726 RMSE 2.246147 <br />
** Pearson Mean val :: 0.236642 <br />
** RMSE Mean val :: 1.779234 <br />
MDM4_protein :: Pearson 0.325648 NRMSE 0.329515 RMSE 0.822269 <br />
** Pearson Mean val :: 0.325648 <br />
** RMSE Mean val :: 0.707059 <br />
PML_protein :: Pearson 0.321667 NRMSE 0.204845 RMSE 0.206389 <br />
** Pearson Mean val :: 0.321667 <br />
** RMSE Mean val :: 0.205740 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
TP53_protein :: Pearson 0.175127 NRMSE 0.687331 RMSE 0.504201 <br />
** Pearson Mean val :: 0.175127 <br />
** RMSE Mean val :: 0.981705 <br />
RFWD2_protein :: Pearson -0.045157 NRMSE 0.802779 RMSE 0.479831 <br />
** Pearson Mean val :: -0.045157 <br />
** RMSE Mean val :: 0.253769 <br />
/usr/local/lib/python3.6/site-packages/scipy/stats/stats.py:3031: RuntimeWarning: invalid value encountered in double_scalars
  prob = _betai(0.5*df, 0.5, df/(df+t_squared))
MYB_protein :: Pearson nan NRMSE 0.893435 RMSE 0.542777 <br />
** Pearson Mean val :: nan <br />
** RMSE Mean val :: 0.911945 <br />
MDM2_protein :: Pearson 0.128112 NRMSE 1.088485 RMSE 0.772470 <br />
** Pearson Mean val :: 0.128112 <br />
** RMSE Mean val :: 1.379492 <br />
/usr/local/lib/python3.6/site-packages/scipy/stats/stats.py:3031: RuntimeWarning: invalid value encountered in double_scalars
  prob = _betai(0.5*df, 0.5, df/(df+t_squared))
MDM4_protein :: Pearson nan NRMSE 0.714131 RMSE 0.579477 <br />
** Pearson Mean val :: nan <br />
** RMSE Mean val :: 0.381677 <br />
PML_protein :: Pearson 0.268237 NRMSE 0.913983 RMSE 0.590141 <br />
** Pearson Mean val :: 0.268237 <br />
** RMSE Mean val :: 0.399814 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
TP53_protein :: Pearson 0.010748 NRMSE 0.675790 RMSE 0.605530 <br />
RFWD2_protein :: Pearson 0.114005 NRMSE 0.857944 RMSE 0.471527 <br />
MYB_protein :: Pearson 0.081068 NRMSE 0.861063 RMSE 0.463113 <br />
MDM2_protein :: Pearson nan NRMSE 1.038875 RMSE 0.307687 <br />
MDM4_protein :: Pearson nan NRMSE 0.708399 RMSE 0.742554 <br />
PML_protein :: Pearson 0.303863 NRMSE 0.918757 RMSE 0.495298 <br />
** Pearson Mean val :: nan <br />
** RMSE Mean val :: 0.684491<br />

* test(['GATA3','NR2F2','JUNB'])
> <br />===  KNN & one gene - one target =====<br />
GATA3_protein :: Pearson 0.417331 NRMSE 0.167375 RMSE 0.419361 <br />
** Pearson Mean val :: 0.417331 <br />
** RMSE Mean val :: 0.367674 <br />
NR2F2_protein :: Pearson 0.332141 NRMSE 0.257286 RMSE 0.477299 <br />
** Pearson Mean val :: 0.332141 <br />
** RMSE Mean val :: 0.541165 <br />
JUNB_protein :: Pearson 0.317119 NRMSE 0.252878 RMSE 0.448036 <br />
** Pearson Mean val :: 0.317119 <br />
** RMSE Mean val :: 0.373693 <br />
<br />===  KNN & many genes - one target ===== <br />
GATA3_protein :: Pearson 0.422730 NRMSE 0.155956 RMSE 0.453362 <br />
** Pearson Mean val :: 0.422730 <br />
** RMSE Mean val :: 0.343957 <br />
NR2F2_protein :: Pearson 0.344592 NRMSE 0.249067 RMSE 0.528067 <br />
** Pearson Mean val :: 0.344592 <br />
** RMSE Mean val :: 0.530100 <br />
JUNB_protein :: Pearson 0.283886 NRMSE 0.229818 RMSE 0.402942 <br />
** Pearson Mean val :: 0.283886 <br />
** RMSE Mean val :: 0.345653 <br />
<br />===  KNN & many genes - many targets =====<br />
GATA3_protein :: Pearson 0.410008 NRMSE 0.165937 RMSE 0.491883 <br />
NR2F2_protein :: Pearson 0.305254 NRMSE 0.262065 RMSE 0.527162 <br />
JUNB_protein :: Pearson 0.315740 NRMSE 0.232924 RMSE 0.412512 <br />
** Pearson Mean val :: 0.343668 <br />
** RMSE Mean val :: 0.422169<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
GATA3_protein :: Pearson 0.415590 NRMSE 0.163819 RMSE 0.461438 <br />
** Pearson Mean val :: 0.415590 <br />
** RMSE Mean val :: 0.360604 <br />
NR2F2_protein :: Pearson 0.300927 NRMSE 0.249448 RMSE 0.478229 <br />
** Pearson Mean val :: 0.300927 <br />
** RMSE Mean val :: 0.528702 <br />
JUNB_protein :: Pearson 0.273841 NRMSE 0.239080 RMSE 0.430300 <br />
** Pearson Mean val :: 0.273841 <br />
** RMSE Mean val :: 0.362553 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
GATA3_protein :: Pearson 0.426373 NRMSE 0.153154 RMSE 0.442850 <br />
** Pearson Mean val :: 0.426373 <br />
** RMSE Mean val :: 0.337240 <br />
NR2F2_protein :: Pearson 0.319672 NRMSE 0.244795 RMSE 0.506055 <br />
** Pearson Mean val :: 0.319672 <br />
** RMSE Mean val :: 0.520377 <br />
JUNB_protein :: Pearson 0.290021 NRMSE 0.239779 RMSE 0.404600 <br />
** Pearson Mean val :: 0.290021 <br />
** RMSE Mean val :: 0.354362 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
GATA3_protein :: Pearson 0.393954 NRMSE 0.178339 RMSE 0.531931 <br />
NR2F2_protein :: Pearson 0.334212 NRMSE 0.260050 RMSE 0.533914 <br />
JUNB_protein :: Pearson 0.311999 NRMSE 0.242948 RMSE 0.433861 <br />
** Pearson Mean val :: 0.346722 <br />
** RMSE Mean val :: 0.435243<br />

* test(['MAP3K1','HRAS','MAP2K4','CDC42'])
> <br />===  KNN & one gene - one target =====<br />
MAP3K1_protein :: Pearson 0.303228 NRMSE 0.242274 RMSE 0.405675 <br />
** Pearson Mean val :: 0.303228 <br />
** RMSE Mean val :: 0.364539 <br />
HRAS_protein :: Pearson 0.297775 NRMSE 0.283160 RMSE 0.420720 <br />
** Pearson Mean val :: 0.297775 <br />
** RMSE Mean val :: 0.409464 <br />
MAP2K4_protein :: Pearson 0.290259 NRMSE 0.249433 RMSE 0.469366 <br />
** Pearson Mean val :: 0.290259 <br />
** RMSE Mean val :: 0.329734 <br />
CDC42_protein :: Pearson 0.260638 NRMSE 0.325392 RMSE 0.335157 <br />
** Pearson Mean val :: 0.260638 <br />
** RMSE Mean val :: 0.286739 <br />
<br />===  KNN & many genes - one target ===== <br />
MAP3K1_protein :: Pearson 0.358376 NRMSE 0.250285 RMSE 0.301243 <br />
** Pearson Mean val :: 0.358376 <br />
** RMSE Mean val :: 0.325224 <br />
HRAS_protein :: Pearson 0.146008 NRMSE 0.282115 RMSE 0.422575 <br />
** Pearson Mean val :: 0.146008 <br />
** RMSE Mean val :: 0.404311 <br />
MAP2K4_protein :: Pearson 0.314825 NRMSE 0.211304 RMSE 0.292045 <br />
** Pearson Mean val :: 0.314825 <br />
** RMSE Mean val :: 0.267347 <br />
CDC42_protein :: Pearson 0.260131 NRMSE 0.342190 RMSE 0.310099 <br />
** Pearson Mean val :: 0.260131 <br />
** RMSE Mean val :: 0.320648 <br />
<br />===  KNN & many genes - many targets =====<br />
MAP3K1_protein :: Pearson 0.379397 NRMSE 0.274187 RMSE 0.310769 <br />
HRAS_protein :: Pearson 0.162903 NRMSE 0.309202 RMSE 0.435836 <br />
MAP2K4_protein :: Pearson 0.291310 NRMSE 0.236122 RMSE 0.292708 <br />
CDC42_protein :: Pearson 0.303931 NRMSE 0.324955 RMSE 0.287907 <br />
** Pearson Mean val :: 0.284385 <br />
** RMSE Mean val :: 0.349782<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
MAP3K1_protein :: Pearson 0.303278 NRMSE 0.236135 RMSE 0.415602 <br />
** Pearson Mean val :: 0.303278 <br />
** RMSE Mean val :: 0.354580 <br />
HRAS_protein :: Pearson 0.266444 NRMSE 0.286488 RMSE 0.404750 <br />
** Pearson Mean val :: 0.266444 <br />
** RMSE Mean val :: 0.414169 <br />
MAP2K4_protein :: Pearson 0.288146 NRMSE 0.254579 RMSE 0.480074 <br />
** Pearson Mean val :: 0.288146 <br />
** RMSE Mean val :: 0.336694 <br />
CDC42_protein :: Pearson 0.246856 NRMSE 0.333361 RMSE 0.350482 <br />
** Pearson Mean val :: 0.246856 <br />
** RMSE Mean val :: 0.293627 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
MAP3K1_protein :: Pearson 0.304757 NRMSE 0.261256 RMSE 0.295323 <br />
** Pearson Mean val :: 0.304757 <br />
** RMSE Mean val :: 0.340849 <br />
HRAS_protein :: Pearson 0.264727 NRMSE 0.290553 RMSE 0.420952 <br />
** Pearson Mean val :: 0.264727 <br />
** RMSE Mean val :: 0.413762 <br />
MAP2K4_protein :: Pearson 0.324326 NRMSE 0.209440 RMSE 0.284540 <br />
** Pearson Mean val :: 0.324326 <br />
** RMSE Mean val :: 0.264041 <br />
CDC42_protein :: Pearson 0.281712 NRMSE 0.335158 RMSE 0.276424 <br />
** Pearson Mean val :: 0.281712 <br />
** RMSE Mean val :: 0.316816 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
MAP3K1_protein :: Pearson 0.378535 NRMSE 0.263665 RMSE 0.318642 <br />
HRAS_protein :: Pearson 0.038549 NRMSE 0.321446 RMSE 0.508436 <br />
MAP2K4_protein :: Pearson 0.318947 NRMSE 0.215368 RMSE 0.228617 <br />
CDC42_protein :: Pearson 0.254218 NRMSE 0.334891 RMSE 0.303652 <br />
** Pearson Mean val :: 0.247562 <br />
** RMSE Mean val :: 0.346503<br />

* test(['SYNE1','SUN1','SUN2','SYNE2','NDE1','TERF2'])
> <br />===  KNN & one gene - one target =====<br />
SYNE1_protein :: Pearson 0.306389 NRMSE 0.241374 RMSE 0.303600 <br />
** Pearson Mean val :: 0.306389 <br />
** RMSE Mean val :: 0.258172 <br />
SUN1_protein :: Pearson 0.323451 NRMSE 0.272077 RMSE 0.287302 <br />
** Pearson Mean val :: 0.323451 <br />
** RMSE Mean val :: 0.360424 <br />
SUN2_protein :: Pearson 0.291660 NRMSE 0.266959 RMSE 0.362618 <br />
** Pearson Mean val :: 0.291660 <br />
** RMSE Mean val :: 0.404312 <br />
SYNE2_protein :: Pearson 0.222069 NRMSE 0.277388 RMSE 0.288912 <br />
** Pearson Mean val :: 0.222069 <br />
** RMSE Mean val :: 0.317524 <br />
NDE1_protein :: Pearson 0.215196 NRMSE 0.281715 RMSE 0.246856 <br />
** Pearson Mean val :: 0.215196 <br />
** RMSE Mean val :: 0.257766 <br />
TERF2_protein :: Pearson 0.269584 NRMSE 0.234272 RMSE 0.189047 <br />
** Pearson Mean val :: 0.269584 <br />
** RMSE Mean val :: 0.218165 <br />
<br />===  KNN & many genes - one target ===== <br />
SYNE1_protein :: Pearson 0.370987 NRMSE 0.257152 RMSE 0.273449 <br />
** Pearson Mean val :: 0.370987 <br />
** RMSE Mean val :: 0.267663 <br />
SUN1_protein :: Pearson 0.324831 NRMSE 0.207908 RMSE 0.294165 <br />
** Pearson Mean val :: 0.324831 <br />
** RMSE Mean val :: 0.275888 <br />
SUN2_protein :: Pearson 0.305023 NRMSE 0.203732 RMSE 0.324212 <br />
** Pearson Mean val :: 0.305023 <br />
** RMSE Mean val :: 0.308662 <br />
SYNE2_protein :: Pearson 0.299377 NRMSE 0.207787 RMSE 0.242737 <br />
** Pearson Mean val :: 0.299377 <br />
** RMSE Mean val :: 0.239025 <br />
NDE1_protein :: Pearson 0.345027 NRMSE 0.239885 RMSE 0.172291 <br />
** Pearson Mean val :: 0.345027 <br />
** RMSE Mean val :: 0.223725 <br />
TERF2_protein :: Pearson 0.284963 NRMSE 0.214762 RMSE 0.201825 <br />
** Pearson Mean val :: 0.284963 <br />
** RMSE Mean val :: 0.201439 <br />
<br />===  KNN & many genes - many targets =====<br />
SYNE1_protein :: Pearson 0.345297 NRMSE 0.239535 RMSE 0.282578 <br />
SUN1_protein :: Pearson 0.283103 NRMSE 0.250105 RMSE 0.304277 <br />
SUN2_protein :: Pearson 0.262894 NRMSE 0.241054 RMSE 0.348641 <br />
SYNE2_protein :: Pearson 0.255162 NRMSE 0.231137 RMSE 0.240444 <br />
NDE1_protein :: Pearson 0.265518 NRMSE 0.259450 RMSE 0.201090 <br />
TERF2_protein :: Pearson 0.270603 NRMSE 0.215356 RMSE 0.173028 <br />
** Pearson Mean val :: 0.280430 <br />
** RMSE Mean val :: 0.276329<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
SYNE1_protein :: Pearson 0.350591 NRMSE 0.247080 RMSE 0.303439 <br />
** Pearson Mean val :: 0.350591 <br />
** RMSE Mean val :: 0.264599 <br />
SUN1_protein :: Pearson 0.328587 NRMSE 0.258680 RMSE 0.283403 <br />
** Pearson Mean val :: 0.328587 <br />
** RMSE Mean val :: 0.343170 <br />
SUN2_protein :: Pearson 0.302929 NRMSE 0.265226 RMSE 0.360301 <br />
** Pearson Mean val :: 0.302929 <br />
** RMSE Mean val :: 0.402133 <br />
SYNE2_protein :: Pearson 0.216579 NRMSE 0.276404 RMSE 0.290292 <br />
** Pearson Mean val :: 0.216579 <br />
** RMSE Mean val :: 0.316297 <br />
NDE1_protein :: Pearson 0.113173 NRMSE 0.302050 RMSE 0.259805 <br />
** Pearson Mean val :: 0.113173 <br />
** RMSE Mean val :: 0.275671 <br />
TERF2_protein :: Pearson 0.277117 NRMSE 0.223185 RMSE 0.187951 <br />
** Pearson Mean val :: 0.277117 <br />
** RMSE Mean val :: 0.208282 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
SYNE1_protein :: Pearson 0.358941 NRMSE 0.254553 RMSE 0.297067 <br />
** Pearson Mean val :: 0.358941 <br />
** RMSE Mean val :: 0.265669 <br />
SUN1_protein :: Pearson 0.320967 NRMSE 0.211784 RMSE 0.267784 <br />
** Pearson Mean val :: 0.320967 <br />
** RMSE Mean val :: 0.281641 <br />
SUN2_protein :: Pearson 0.292780 NRMSE 0.208667 RMSE 0.333154 <br />
** Pearson Mean val :: 0.292780 <br />
** RMSE Mean val :: 0.316841 <br />
SYNE2_protein :: Pearson 0.290142 NRMSE 0.214105 RMSE 0.234019 <br />
** Pearson Mean val :: 0.290142 <br />
** RMSE Mean val :: 0.245759 <br />
NDE1_protein :: Pearson 0.270714 NRMSE 0.238223 RMSE 0.180110 <br />
** Pearson Mean val :: 0.270714 <br />
** RMSE Mean val :: 0.222754 <br />
TERF2_protein :: Pearson 0.285240 NRMSE 0.212042 RMSE 0.193789 <br />
** Pearson Mean val :: 0.285240 <br />
** RMSE Mean val :: 0.201993 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
SYNE1_protein :: Pearson 0.303556 NRMSE 0.247583 RMSE 0.296850 <br />
SUN1_protein :: Pearson 0.292290 NRMSE 0.253158 RMSE 0.341471 <br />
SUN2_protein :: Pearson 0.279745 NRMSE 0.231140 RMSE 0.333947 <br />
SYNE2_protein :: Pearson 0.269392 NRMSE 0.230796 RMSE 0.236893 <br />
NDE1_protein :: Pearson 0.164203 NRMSE 0.259479 RMSE 0.211238 <br />
TERF2_protein :: Pearson 0.247735 NRMSE 0.232280 RMSE 0.198879 <br />
** Pearson Mean val :: 0.259487 <br />
** RMSE Mean val :: 0.277970<br />

* test(['MYC','MAX','BCAT1','DDX18','MINA','ETV3'])
> <br />===  KNN & one gene - one target =====<br />
MYC_protein :: Pearson 0.467547 NRMSE 0.446672 RMSE 0.485187 <br />
** Pearson Mean val :: 0.467547 <br />
** RMSE Mean val :: 0.669089 <br />
MAX_protein :: Pearson 0.342380 NRMSE 0.301501 RMSE 0.387035 <br />
** Pearson Mean val :: 0.342380 <br />
** RMSE Mean val :: 0.428621 <br />
BCAT1_protein :: Pearson 0.284960 NRMSE 0.250655 RMSE 0.696749 <br />
** Pearson Mean val :: 0.284960 <br />
** RMSE Mean val :: 0.538637 <br />
DDX18_protein :: Pearson 0.290136 NRMSE 0.281486 RMSE 0.340963 <br />
** Pearson Mean val :: 0.290136 <br />
** RMSE Mean val :: 0.317055 <br />
MINA_protein :: Pearson 0.340137 NRMSE 0.160058 RMSE 0.335235 <br />
** Pearson Mean val :: 0.340137 <br />
** RMSE Mean val :: 0.339502 <br />
ETV3_protein :: Pearson 0.320505 NRMSE 0.348237 RMSE 0.400760 <br />
** Pearson Mean val :: 0.320505 <br />
** RMSE Mean val :: 0.599935 <br />
<br />===  KNN & many genes - one target ===== <br />
MYC_protein :: Pearson 0.461217 NRMSE 0.361449 RMSE 0.325890 <br />
** Pearson Mean val :: 0.461217 <br />
** RMSE Mean val :: 0.547781 <br />
MAX_protein :: Pearson 0.444412 NRMSE 0.431490 RMSE 0.549389 <br />
** Pearson Mean val :: 0.444412 <br />
** RMSE Mean val :: 0.320162 <br />
BCAT1_protein :: Pearson 0.320870 NRMSE 0.468711 RMSE 0.619700 <br />
** Pearson Mean val :: 0.320870 <br />
** RMSE Mean val :: 0.601436 <br />
DDX18_protein :: Pearson 0.427887 NRMSE 0.408715 RMSE 0.184314 <br />
** Pearson Mean val :: 0.427887 <br />
** RMSE Mean val :: 0.306572 <br />
MINA_protein :: Pearson 0.470875 NRMSE 0.233040 RMSE 0.121495 <br />
** Pearson Mean val :: 0.470875 <br />
** RMSE Mean val :: 0.315442 <br />
ETV3_protein :: Pearson 0.300077 NRMSE 0.443303 RMSE 1.009775 <br />
** Pearson Mean val :: 0.300077 <br />
** RMSE Mean val :: 0.607538 <br />
<br />===  KNN & many genes - many targets =====<br />
MYC_protein :: Pearson 0.464787 NRMSE 0.407208 RMSE 0.347069 <br />
MAX_protein :: Pearson 0.113406 NRMSE 0.519014 RMSE 0.573338 <br />
BCAT1_protein :: Pearson 0.284808 NRMSE 0.495099 RMSE 0.779389 <br />
DDX18_protein :: Pearson 0.469143 NRMSE 0.432983 RMSE 0.183251 <br />
MINA_protein :: Pearson 0.469023 NRMSE 0.289167 RMSE 0.203276 <br />
ETV3_protein :: Pearson -0.049736 NRMSE 0.592645 RMSE 0.977840 <br />
** Pearson Mean val :: 0.291905 <br />
** RMSE Mean val :: 0.512537<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
MYC_protein :: Pearson 0.454258 NRMSE 0.452947 RMSE 0.590179 <br />
** Pearson Mean val :: 0.454258 <br />
** RMSE Mean val :: 0.668468 <br />
MAX_protein :: Pearson 0.314844 NRMSE 0.279099 RMSE 0.325171 <br />
** Pearson Mean val :: 0.314844 <br />
** RMSE Mean val :: 0.396692 <br />
BCAT1_protein :: Pearson 0.303342 NRMSE 0.240143 RMSE 0.703418 <br />
** Pearson Mean val :: 0.303342 <br />
** RMSE Mean val :: 0.522382 <br />
DDX18_protein :: Pearson 0.256953 NRMSE 0.271782 RMSE 0.307805 <br />
** Pearson Mean val :: 0.256953 <br />
** RMSE Mean val :: 0.306877 <br />
MINA_protein :: Pearson 0.326926 NRMSE 0.164893 RMSE 0.333208 <br />
** Pearson Mean val :: 0.326926 <br />
** RMSE Mean val :: 0.349429 <br />
ETV3_protein :: Pearson 0.300424 NRMSE 0.350747 RMSE 0.426004 <br />
** Pearson Mean val :: 0.300424 <br />
** RMSE Mean val :: 0.596915 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
MYC_protein :: Pearson 0.457404 NRMSE 0.409256 RMSE 0.444949 <br />
** Pearson Mean val :: 0.457404 <br />
** RMSE Mean val :: 0.617079 <br />
MAX_protein :: Pearson 0.447884 NRMSE 0.432746 RMSE 0.544949 <br />
** Pearson Mean val :: 0.447884 <br />
** RMSE Mean val :: 0.318200 <br />
BCAT1_protein :: Pearson 0.416498 NRMSE 0.481362 RMSE 0.671330 <br />
** Pearson Mean val :: 0.416498 <br />
** RMSE Mean val :: 0.628787 <br />
DDX18_protein :: Pearson 0.468221 NRMSE 0.405493 RMSE 0.165181 <br />
** Pearson Mean val :: 0.468221 <br />
** RMSE Mean val :: 0.304648 <br />
MINA_protein :: Pearson 0.472651 NRMSE 0.235666 RMSE 0.175084 <br />
** Pearson Mean val :: 0.472651 <br />
** RMSE Mean val :: 0.304571 <br />
ETV3_protein :: Pearson 0.427960 NRMSE 0.400472 RMSE 1.093036 <br />
** Pearson Mean val :: 0.427960 <br />
** RMSE Mean val :: 0.568834 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
MYC_protein :: Pearson 0.464020 NRMSE 0.423323 RMSE 0.360927 <br />
MAX_protein :: Pearson 0.373924 NRMSE 0.437651 RMSE 0.616698 <br />
BCAT1_protein :: Pearson 0.431628 NRMSE 0.456406 RMSE 0.803861 <br />
DDX18_protein :: Pearson 0.466503 NRMSE 0.437618 RMSE 0.148535 <br />
MINA_protein :: Pearson 0.463521 NRMSE 0.316417 RMSE 0.204178 <br />
ETV3_protein :: Pearson 0.166438 NRMSE 0.603325 RMSE 0.969324 <br />
** Pearson Mean val :: 0.394339 <br />
** RMSE Mean val :: 0.503449<br />

* test(['COX6C','COX7B','COX7C','COX6B1','COX6A1','COX5A'])
> <br />===  KNN & one gene - one target =====<br />
COX6C_protein :: Pearson 0.353950 NRMSE 0.278202 RMSE 0.508945 <br />
** Pearson Mean val :: 0.353950 <br />
** RMSE Mean val :: 0.550554 <br />
COX7B_protein :: Pearson 0.366035 NRMSE 0.294392 RMSE 1.280579 <br />
** Pearson Mean val :: 0.366035 <br />
** RMSE Mean val :: 1.248555 <br />
COX7C_protein :: Pearson 0.412269 NRMSE 0.299753 RMSE 0.469003 <br />
** Pearson Mean val :: 0.412269 <br />
** RMSE Mean val :: 0.474110 <br />
COX6B1_protein :: Pearson 0.281128 NRMSE 0.331718 RMSE 0.346949 <br />
** Pearson Mean val :: 0.281128 <br />
** RMSE Mean val :: 0.363700 <br />
COX6A1_protein :: Pearson 0.346936 NRMSE 0.265567 RMSE 0.296385 <br />
** Pearson Mean val :: 0.346936 <br />
** RMSE Mean val :: 0.322211 <br />
COX5A_protein :: Pearson 0.320147 NRMSE 0.258616 RMSE 0.320247 <br />
** Pearson Mean val :: 0.320147 <br />
** RMSE Mean val :: 0.294490 <br />
<br />===  KNN & many genes - one target ===== <br />
COX6C_protein :: Pearson 0.229163 NRMSE 0.277116 RMSE 0.716179 <br />
** Pearson Mean val :: 0.229163 <br />
** RMSE Mean val :: 0.542140 <br />
COX7B_protein :: Pearson 0.301714 NRMSE 0.270623 RMSE 1.188130 <br />
** Pearson Mean val :: 0.301714 <br />
** RMSE Mean val :: 1.143157 <br />
COX7C_protein :: Pearson 0.330927 NRMSE 0.291827 RMSE 0.507343 <br />
** Pearson Mean val :: 0.330927 <br />
** RMSE Mean val :: 0.445217 <br />
COX6B1_protein :: Pearson 0.289116 NRMSE 0.259451 RMSE 0.261435 <br />
** Pearson Mean val :: 0.289116 <br />
** RMSE Mean val :: 0.272416 <br />
COX6A1_protein :: Pearson 0.261609 NRMSE 0.236259 RMSE 0.342286 <br />
** Pearson Mean val :: 0.261609 <br />
** RMSE Mean val :: 0.268028 <br />
COX5A_protein :: Pearson 0.275542 NRMSE 0.274630 RMSE 0.335472 <br />
** Pearson Mean val :: 0.275542 <br />
** RMSE Mean val :: 0.259373 <br />
<br />===  KNN & many genes - many targets =====<br />
COX6C_protein :: Pearson 0.358216 NRMSE 0.265384 RMSE 0.560711 <br />
COX7B_protein :: Pearson 0.373567 NRMSE 0.284902 RMSE 1.357435 <br />
COX7C_protein :: Pearson 0.250724 NRMSE 0.308681 RMSE 0.492800 <br />
COX6B1_protein :: Pearson 0.168443 NRMSE 0.318003 RMSE 0.353931 <br />
COX6A1_protein :: Pearson 0.148214 NRMSE 0.301593 RMSE 0.389870 <br />
COX5A_protein :: Pearson 0.300440 NRMSE 0.313505 RMSE 0.355064 <br />
** Pearson Mean val :: 0.266601 <br />
** RMSE Mean val :: 0.525382<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
COX6C_protein :: Pearson 0.347880 NRMSE 0.269224 RMSE 0.477416 <br />
** Pearson Mean val :: 0.347880 <br />
** RMSE Mean val :: 0.532077 <br />
COX7B_protein :: Pearson 0.310657 NRMSE 0.300644 RMSE 1.317934 <br />
** Pearson Mean val :: 0.310657 <br />
** RMSE Mean val :: 1.274796 <br />
COX7C_protein :: Pearson 0.398652 NRMSE 0.302006 RMSE 0.454336 <br />
** Pearson Mean val :: 0.398652 <br />
** RMSE Mean val :: 0.479699 <br />
COX6B1_protein :: Pearson 0.081677 NRMSE 0.350154 RMSE 0.393640 <br />
** Pearson Mean val :: 0.081677 <br />
** RMSE Mean val :: 0.385504 <br />
COX6A1_protein :: Pearson 0.343406 NRMSE 0.267157 RMSE 0.306957 <br />
** Pearson Mean val :: 0.343406 <br />
** RMSE Mean val :: 0.325480 <br />
COX5A_protein :: Pearson 0.325955 NRMSE 0.248327 RMSE 0.327235 <br />
** Pearson Mean val :: 0.325955 <br />
** RMSE Mean val :: 0.283172 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
COX6C_protein :: Pearson 0.225931 NRMSE 0.274002 RMSE 0.666391 <br />
** Pearson Mean val :: 0.225931 <br />
** RMSE Mean val :: 0.536795 <br />
COX7B_protein :: Pearson 0.298125 NRMSE 0.266017 RMSE 1.095816 <br />
** Pearson Mean val :: 0.298125 <br />
** RMSE Mean val :: 1.126946 <br />
COX7C_protein :: Pearson 0.317714 NRMSE 0.288191 RMSE 0.499882 <br />
** Pearson Mean val :: 0.317714 <br />
** RMSE Mean val :: 0.438782 <br />
COX6B1_protein :: Pearson 0.270132 NRMSE 0.273520 RMSE 0.302203 <br />
** Pearson Mean val :: 0.270132 <br />
** RMSE Mean val :: 0.287428 <br />
COX6A1_protein :: Pearson 0.279520 NRMSE 0.232063 RMSE 0.333804 <br />
** Pearson Mean val :: 0.279520 <br />
** RMSE Mean val :: 0.262013 <br />
COX5A_protein :: Pearson 0.274490 NRMSE 0.273327 RMSE 0.319634 <br />
** Pearson Mean val :: 0.274490 <br />
** RMSE Mean val :: 0.256999 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
COX6C_protein :: Pearson 0.308346 NRMSE 0.268544 RMSE 0.597902 <br />
COX7B_protein :: Pearson 0.417792 NRMSE 0.280856 RMSE 1.264948 <br />
COX7C_protein :: Pearson 0.339787 NRMSE 0.295086 RMSE 0.453096 <br />
COX6B1_protein :: Pearson 0.176942 NRMSE 0.303498 RMSE 0.324472 <br />
COX6A1_protein :: Pearson 0.190550 NRMSE 0.292215 RMSE 0.364385 <br />
COX5A_protein :: Pearson 0.348448 NRMSE 0.320075 RMSE 0.369846 <br />
** Pearson Mean val :: 0.296977 <br />
** RMSE Mean val :: 0.517528<br />

* test(['RAD21','STAG1','STAG2','SMC3','SMC1A'])
> <br />===  KNN & one gene - one target =====<br />
RAD21_protein :: Pearson 0.270013 NRMSE 0.274707 RMSE 0.155540 <br />
** Pearson Mean val :: 0.270013 <br />
** RMSE Mean val :: 0.174112 <br />
STAG1_protein :: Pearson 0.288101 NRMSE 0.259451 RMSE 0.203277 <br />
** Pearson Mean val :: 0.288101 <br />
** RMSE Mean val :: 0.227211 <br />
STAG2_protein :: Pearson 0.302224 NRMSE 0.257623 RMSE 0.363821 <br />
** Pearson Mean val :: 0.302224 <br />
** RMSE Mean val :: 0.298854 <br />
SMC3_protein :: Pearson 0.288152 NRMSE 0.249115 RMSE 0.197673 <br />
** Pearson Mean val :: 0.288152 <br />
** RMSE Mean val :: 0.214844 <br />
SMC1A_protein :: Pearson 0.362672 NRMSE 0.285169 RMSE 0.210022 <br />
** Pearson Mean val :: 0.362672 <br />
** RMSE Mean val :: 0.227718 <br />
<br />===  KNN & many genes - one target ===== <br />
RAD21_protein :: Pearson 0.314616 NRMSE 0.235984 RMSE 0.116404 <br />
** Pearson Mean val :: 0.314616 <br />
** RMSE Mean val :: 0.149939 <br />
STAG1_protein :: Pearson 0.287385 NRMSE 0.222461 RMSE 0.142083 <br />
** Pearson Mean val :: 0.287385 <br />
** RMSE Mean val :: 0.201395 <br />
STAG2_protein :: Pearson 0.397221 NRMSE 0.157770 RMSE 0.222326 <br />
** Pearson Mean val :: 0.397221 <br />
** RMSE Mean val :: 0.182325 <br />
SMC3_protein :: Pearson 0.436535 NRMSE 0.125671 RMSE 0.114433 <br />
** Pearson Mean val :: 0.436535 <br />
** RMSE Mean val :: 0.107897 <br />
SMC1A_protein :: Pearson 0.452149 NRMSE 0.117947 RMSE 0.091724 <br />
** Pearson Mean val :: 0.452149 <br />
** RMSE Mean val :: 0.093678 <br />
<br />===  KNN & many genes - many targets =====<br />
RAD21_protein :: Pearson 0.300232 NRMSE 0.305690 RMSE 0.136973 <br />
STAG1_protein :: Pearson 0.396965 NRMSE 0.259134 RMSE 0.154411 <br />
STAG2_protein :: Pearson 0.288779 NRMSE 0.243472 RMSE 0.296238 <br />
SMC3_protein :: Pearson 0.233705 NRMSE 0.252534 RMSE 0.170479 <br />
SMC1A_protein :: Pearson 0.197085 NRMSE 0.264102 RMSE 0.173930 <br />
** Pearson Mean val :: 0.283353 <br />
** RMSE Mean val :: 0.226993<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
RAD21_protein :: Pearson 0.301366 NRMSE 0.291495 RMSE 0.164441 <br />
** Pearson Mean val :: 0.301366 <br />
** RMSE Mean val :: 0.184468 <br />
STAG1_protein :: Pearson 0.332376 NRMSE 0.263874 RMSE 0.198077 <br />
** Pearson Mean val :: 0.332376 <br />
** RMSE Mean val :: 0.227042 <br />
STAG2_protein :: Pearson 0.346822 NRMSE 0.262766 RMSE 0.353582 <br />
** Pearson Mean val :: 0.346822 <br />
** RMSE Mean val :: 0.303784 <br />
SMC3_protein :: Pearson 0.285134 NRMSE 0.245349 RMSE 0.195855 <br />
** Pearson Mean val :: 0.285134 <br />
** RMSE Mean val :: 0.212395 <br />
SMC1A_protein :: Pearson 0.364364 NRMSE 0.281108 RMSE 0.209732 <br />
** Pearson Mean val :: 0.364364 <br />
** RMSE Mean val :: 0.223694 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
RAD21_protein :: Pearson 0.332175 NRMSE 0.231174 RMSE 0.107504 <br />
** Pearson Mean val :: 0.332175 <br />
** RMSE Mean val :: 0.146854 <br />
STAG1_protein :: Pearson 0.279459 NRMSE 0.229814 RMSE 0.167130 <br />
** Pearson Mean val :: 0.279459 <br />
** RMSE Mean val :: 0.210204 <br />
STAG2_protein :: Pearson 0.384333 NRMSE 0.163820 RMSE 0.226613 <br />
** Pearson Mean val :: 0.384333 <br />
** RMSE Mean val :: 0.189024 <br />
SMC3_protein :: Pearson 0.425187 NRMSE 0.135859 RMSE 0.118674 <br />
** Pearson Mean val :: 0.425187 <br />
** RMSE Mean val :: 0.116410 <br />
SMC1A_protein :: Pearson 0.455121 NRMSE 0.113701 RMSE 0.091172 <br />
** Pearson Mean val :: 0.455121 <br />
** RMSE Mean val :: 0.090144 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
RAD21_protein :: Pearson 0.270057 NRMSE 0.282524 RMSE 0.142340 <br />
STAG1_protein :: Pearson 0.335427 NRMSE 0.258328 RMSE 0.182334 <br />
STAG2_protein :: Pearson 0.271280 NRMSE 0.243426 RMSE 0.325997 <br />
SMC3_protein :: Pearson 0.304591 NRMSE 0.255216 RMSE 0.189356 <br />
SMC1A_protein :: Pearson 0.221896 NRMSE 0.258471 RMSE 0.191966 <br />
** Pearson Mean val :: 0.280650 <br />
** RMSE Mean val :: 0.223258<br />

* test(['EXT1','EXT2','OSTF1','KIF2C'])
> <br />===  KNN & one gene - one target =====<br />
EXT1_protein :: Pearson 0.330686 NRMSE 0.334098 RMSE 0.498896 <br />
** Pearson Mean val :: 0.330686 <br />
** RMSE Mean val :: 0.471034 <br />
EXT2_protein :: Pearson 0.393962 NRMSE 0.299515 RMSE 0.522746 <br />
** Pearson Mean val :: 0.393962 <br />
** RMSE Mean val :: 0.479510 <br />
OSTF1_protein :: Pearson 0.286450 NRMSE 0.304946 RMSE 0.334163 <br />
** Pearson Mean val :: 0.286450 <br />
** RMSE Mean val :: 0.285647 <br />
KIF2C_protein :: Pearson 0.331054 NRMSE 0.188238 RMSE 0.487881 <br />
** Pearson Mean val :: 0.331054 <br />
** RMSE Mean val :: 0.385997 <br />
<br />===  KNN & many genes - one target ===== <br />
EXT1_protein :: Pearson 0.323373 NRMSE 0.328312 RMSE 0.336301 <br />
** Pearson Mean val :: 0.323373 <br />
** RMSE Mean val :: 0.356003 <br />
EXT2_protein :: Pearson 0.298523 NRMSE 0.237615 RMSE 0.317495 <br />
** Pearson Mean val :: 0.298523 <br />
** RMSE Mean val :: 0.330022 <br />
OSTF1_protein :: Pearson 0.333072 NRMSE 0.306711 RMSE 0.291179 <br />
** Pearson Mean val :: 0.333072 <br />
** RMSE Mean val :: 0.281372 <br />
KIF2C_protein :: Pearson 0.366099 NRMSE 0.238209 RMSE 0.382442 <br />
** Pearson Mean val :: 0.366099 <br />
** RMSE Mean val :: 0.399570 <br />
<br />===  KNN & many genes - many targets =====<br />
EXT1_protein :: Pearson 0.347080 NRMSE 0.350343 RMSE 0.373151 <br />
EXT2_protein :: Pearson 0.349546 NRMSE 0.275288 RMSE 0.306823 <br />
OSTF1_protein :: Pearson 0.304346 NRMSE 0.288086 RMSE 0.268295 <br />
KIF2C_protein :: Pearson 0.315828 NRMSE 0.267617 RMSE 0.492093 <br />
** Pearson Mean val :: 0.329200 <br />
** RMSE Mean val :: 0.368513<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
EXT1_protein :: Pearson 0.289858 NRMSE 0.324128 RMSE 0.496920 <br />
** Pearson Mean val :: 0.289858 <br />
** RMSE Mean val :: 0.460692 <br />
EXT2_protein :: Pearson 0.391841 NRMSE 0.289369 RMSE 0.495841 <br />
** Pearson Mean val :: 0.391841 <br />
** RMSE Mean val :: 0.470139 <br />
OSTF1_protein :: Pearson 0.350455 NRMSE 0.308745 RMSE 0.309395 <br />
** Pearson Mean val :: 0.350455 <br />
** RMSE Mean val :: 0.287858 <br />
KIF2C_protein :: Pearson 0.342639 NRMSE 0.182504 RMSE 0.471413 <br />
** Pearson Mean val :: 0.342639 <br />
** RMSE Mean val :: 0.375455 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
EXT1_protein :: Pearson 0.305123 NRMSE 0.304714 RMSE 0.297143 <br />
** Pearson Mean val :: 0.305123 <br />
** RMSE Mean val :: 0.335704 <br />
EXT2_protein :: Pearson 0.296472 NRMSE 0.248231 RMSE 0.302596 <br />
** Pearson Mean val :: 0.296472 <br />
** RMSE Mean val :: 0.343916 <br />
OSTF1_protein :: Pearson 0.353222 NRMSE 0.297102 RMSE 0.287157 <br />
** Pearson Mean val :: 0.353222 <br />
** RMSE Mean val :: 0.274248 <br />
KIF2C_protein :: Pearson 0.378340 NRMSE 0.227318 RMSE 0.394807 <br />
** Pearson Mean val :: 0.378340 <br />
** RMSE Mean val :: 0.375351 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
EXT1_protein :: Pearson 0.283252 NRMSE 0.339880 RMSE 0.316899 <br />
EXT2_protein :: Pearson 0.372353 NRMSE 0.281910 RMSE 0.300599 <br />
OSTF1_protein :: Pearson 0.307987 NRMSE 0.289786 RMSE 0.286693 <br />
KIF2C_protein :: Pearson 0.352448 NRMSE 0.232921 RMSE 0.443941 <br />
** Pearson Mean val :: 0.329010 <br />
** RMSE Mean val :: 0.356549<br />

* test(['CCND1','CDK4','RB1','TFDP1','CDK6'])
> <br />===  KNN & one gene - one target =====<br />
CCND1_protein :: Pearson 0.375465 NRMSE 0.171750 RMSE 0.413681 <br />
** Pearson Mean val :: 0.375465 <br />
** RMSE Mean val :: 0.423425 <br />
CDK4_protein :: Pearson 0.363999 NRMSE 0.300156 RMSE 0.393260 <br />
** Pearson Mean val :: 0.363999 <br />
** RMSE Mean val :: 0.324662 <br />
RB1_protein :: Pearson 0.299141 NRMSE 0.272557 RMSE 0.305226 <br />
** Pearson Mean val :: 0.299141 <br />
** RMSE Mean val :: 0.325710 <br />
TFDP1_protein :: Pearson 0.289894 NRMSE 0.255843 RMSE 0.246677 <br />
** Pearson Mean val :: 0.289894 <br />
** RMSE Mean val :: 0.258751 <br />
CDK6_protein :: Pearson 0.355102 NRMSE 0.217073 RMSE 0.427372 <br />
** Pearson Mean val :: 0.355102 <br />
** RMSE Mean val :: 0.345661 <br />
<br />===  KNN & many genes - one target ===== <br />
CCND1_protein :: Pearson 0.383627 NRMSE 0.161830 RMSE 0.380096 <br />
** Pearson Mean val :: 0.383627 <br />
** RMSE Mean val :: 0.405270 <br />
CDK4_protein :: Pearson 0.261983 NRMSE 0.275222 RMSE 0.380099 <br />
** Pearson Mean val :: 0.261983 <br />
** RMSE Mean val :: 0.268599 <br />
RB1_protein :: Pearson 0.286408 NRMSE 0.200192 RMSE 0.349730 <br />
** Pearson Mean val :: 0.286408 <br />
** RMSE Mean val :: 0.294890 <br />
TFDP1_protein :: Pearson 0.280837 NRMSE 0.221054 RMSE 0.254890 <br />
** Pearson Mean val :: 0.280837 <br />
** RMSE Mean val :: 0.243136 <br />
CDK6_protein :: Pearson 0.333023 NRMSE 0.223779 RMSE 0.500778 <br />
** Pearson Mean val :: 0.333023 <br />
** RMSE Mean val :: 0.366338 <br />
<br />===  KNN & many genes - many targets =====<br />
CCND1_protein :: Pearson 0.368156 NRMSE 0.175492 RMSE 0.482722 <br />
CDK4_protein :: Pearson 0.282456 NRMSE 0.272034 RMSE 0.383446 <br />
RB1_protein :: Pearson 0.278312 NRMSE 0.216470 RMSE 0.359415 <br />
TFDP1_protein :: Pearson 0.274365 NRMSE 0.236052 RMSE 0.271004 <br />
CDK6_protein :: Pearson 0.342544 NRMSE 0.209768 RMSE 0.472157 <br />
** Pearson Mean val :: 0.309167 <br />
** RMSE Mean val :: 0.326732<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
CCND1_protein :: Pearson 0.385158 NRMSE 0.165847 RMSE 0.375089 <br />
** Pearson Mean val :: 0.385158 <br />
** RMSE Mean val :: 0.407664 <br />
CDK4_protein :: Pearson 0.394650 NRMSE 0.293730 RMSE 0.402666 <br />
** Pearson Mean val :: 0.394650 <br />
** RMSE Mean val :: 0.319670 <br />
RB1_protein :: Pearson 0.294202 NRMSE 0.273615 RMSE 0.290463 <br />
** Pearson Mean val :: 0.294202 <br />
** RMSE Mean val :: 0.325249 <br />
TFDP1_protein :: Pearson 0.274898 NRMSE 0.257383 RMSE 0.225200 <br />
** Pearson Mean val :: 0.274898 <br />
** RMSE Mean val :: 0.259920 <br />
CDK6_protein :: Pearson 0.327340 NRMSE 0.237833 RMSE 0.455504 <br />
** Pearson Mean val :: 0.327340 <br />
** RMSE Mean val :: 0.373927 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
CCND1_protein :: Pearson 0.388348 NRMSE 0.160942 RMSE 0.425722 <br />
** Pearson Mean val :: 0.388348 <br />
** RMSE Mean val :: 0.403978 <br />
CDK4_protein :: Pearson 0.250345 NRMSE 0.273182 RMSE 0.372270 <br />
** Pearson Mean val :: 0.250345 <br />
** RMSE Mean val :: 0.267252 <br />
RB1_protein :: Pearson 0.302359 NRMSE 0.202619 RMSE 0.339789 <br />
** Pearson Mean val :: 0.302359 <br />
** RMSE Mean val :: 0.298053 <br />
TFDP1_protein :: Pearson 0.296934 NRMSE 0.223994 RMSE 0.250657 <br />
** Pearson Mean val :: 0.296934 <br />
** RMSE Mean val :: 0.245316 <br />
CDK6_protein :: Pearson 0.342990 NRMSE 0.213459 RMSE 0.505914 <br />
** Pearson Mean val :: 0.342990 <br />
** RMSE Mean val :: 0.353903 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
CCND1_protein :: Pearson 0.373940 NRMSE 0.171635 RMSE 0.439496 <br />
CDK4_protein :: Pearson 0.264724 NRMSE 0.259955 RMSE 0.372092 <br />
RB1_protein :: Pearson 0.305155 NRMSE 0.212012 RMSE 0.342910 <br />
TFDP1_protein :: Pearson 0.222556 NRMSE 0.236231 RMSE 0.290905 <br />
CDK6_protein :: Pearson 0.309681 NRMSE 0.227446 RMSE 0.509141 <br />
** Pearson Mean val :: 0.295211 <br />
** RMSE Mean val :: 0.326686<br />

* test(['NDRG1','ANXA5','CNDP2','MAOA','NDRG3','NDRG4'])
> <br />===  KNN & one gene - one target =====<br />
NDRG1_protein :: Pearson 0.328136 NRMSE 0.268104 RMSE 0.481233 <br />
** Pearson Mean val :: 0.328136 <br />
** RMSE Mean val :: 0.480255 <br />
ANXA5_protein :: Pearson 0.335207 NRMSE 0.261794 RMSE 0.361746 <br />
** Pearson Mean val :: 0.335207 <br />
** RMSE Mean val :: 0.362079 <br />
CNDP2_protein :: Pearson 0.322635 NRMSE 0.237886 RMSE 0.234006 <br />
** Pearson Mean val :: 0.322635 <br />
** RMSE Mean val :: 0.234007 <br />
MAOA_protein :: Pearson 0.289194 NRMSE 0.278982 RMSE 0.900682 <br />
** Pearson Mean val :: 0.289194 <br />
** RMSE Mean val :: 0.901033 <br />
NDRG3_protein :: Pearson 0.309483 NRMSE 0.210703 RMSE 0.238002 <br />
** Pearson Mean val :: 0.309483 <br />
** RMSE Mean val :: 0.231585 <br />
NDRG4_protein :: Pearson 0.140086 NRMSE 0.435349 RMSE 1.576678 <br />
** Pearson Mean val :: 0.140086 <br />
** RMSE Mean val :: 1.118181 <br />
<br />===  KNN & many genes - one target ===== <br />
NDRG1_protein :: Pearson 0.420953 NRMSE 0.393883 RMSE 0.686715 <br />
** Pearson Mean val :: 0.420953 <br />
** RMSE Mean val :: 0.589710 <br />
ANXA5_protein :: Pearson 0.367748 NRMSE 0.345707 RMSE 0.279015 <br />
** Pearson Mean val :: 0.367748 <br />
** RMSE Mean val :: 0.306301 <br />
CNDP2_protein :: Pearson 0.421586 NRMSE 0.282983 RMSE 0.168615 <br />
** Pearson Mean val :: 0.421586 <br />
** RMSE Mean val :: 0.231695 <br />
MAOA_protein :: Pearson 0.400364 NRMSE 0.360431 RMSE 1.079822 <br />
** Pearson Mean val :: 0.400364 <br />
** RMSE Mean val :: 0.833623 <br />
NDRG3_protein :: Pearson 0.426879 NRMSE 0.308118 RMSE 0.208931 <br />
** Pearson Mean val :: 0.426879 <br />
** RMSE Mean val :: 0.220671 <br />
NDRG4_protein :: Pearson 0.390249 NRMSE 0.388058 RMSE 1.180105 <br />
** Pearson Mean val :: 0.390249 <br />
** RMSE Mean val :: 0.931849 <br />
<br />===  KNN & many genes - many targets =====<br />
NDRG1_protein :: Pearson 0.418067 NRMSE 0.394646 RMSE 0.700091 <br />
ANXA5_protein :: Pearson 0.395718 NRMSE 0.371227 RMSE 0.323179 <br />
CNDP2_protein :: Pearson 0.409085 NRMSE 0.320509 RMSE 0.228675 <br />
MAOA_protein :: Pearson 0.408232 NRMSE 0.433416 RMSE 1.110804 <br />
NDRG3_protein :: Pearson 0.327755 NRMSE 0.407737 RMSE 0.318542 <br />
NDRG4_protein :: Pearson 0.370863 NRMSE 0.435847 RMSE 0.996295 <br />
** Pearson Mean val :: 0.388287 <br />
** RMSE Mean val :: 0.565434<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
NDRG1_protein :: Pearson 0.293895 NRMSE 0.261217 RMSE 0.442800 <br />
** Pearson Mean val :: 0.293895 <br />
** RMSE Mean val :: 0.473037 <br />
ANXA5_protein :: Pearson 0.333555 NRMSE 0.249945 RMSE 0.365279 <br />
** Pearson Mean val :: 0.333555 <br />
** RMSE Mean val :: 0.349973 <br />
CNDP2_protein :: Pearson 0.315950 NRMSE 0.237135 RMSE 0.248534 <br />
** Pearson Mean val :: 0.315950 <br />
** RMSE Mean val :: 0.234231 <br />
MAOA_protein :: Pearson 0.282987 NRMSE 0.260395 RMSE 0.896213 <br />
** Pearson Mean val :: 0.282987 <br />
** RMSE Mean val :: 0.842674 <br />
NDRG3_protein :: Pearson 0.324773 NRMSE 0.209067 RMSE 0.224957 <br />
** Pearson Mean val :: 0.324773 <br />
** RMSE Mean val :: 0.229168 <br />
NDRG4_protein :: Pearson 0.128173 NRMSE 0.511494 RMSE 1.361033 <br />
** Pearson Mean val :: 0.128173 <br />
** RMSE Mean val :: 1.208819 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
NDRG1_protein :: Pearson 0.442129 NRMSE 0.327147 RMSE 0.558107 <br />
** Pearson Mean val :: 0.442129 <br />
** RMSE Mean val :: 0.497114 <br />
ANXA5_protein :: Pearson 0.304727 NRMSE 0.353026 RMSE 0.277786 <br />
** Pearson Mean val :: 0.304727 <br />
** RMSE Mean val :: 0.310939 <br />
CNDP2_protein :: Pearson 0.412050 NRMSE 0.296765 RMSE 0.195600 <br />
** Pearson Mean val :: 0.412050 <br />
** RMSE Mean val :: 0.243083 <br />
MAOA_protein :: Pearson 0.345277 NRMSE 0.416600 RMSE 1.117274 <br />
** Pearson Mean val :: 0.345277 <br />
** RMSE Mean val :: 0.927024 <br />
NDRG3_protein :: Pearson 0.405820 NRMSE 0.300629 RMSE 0.204282 <br />
** Pearson Mean val :: 0.405820 <br />
** RMSE Mean val :: 0.221351 <br />
NDRG4_protein :: Pearson 0.423561 NRMSE 0.317032 RMSE 1.078448 <br />
** Pearson Mean val :: 0.423561 <br />
** RMSE Mean val :: 0.800630 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
NDRG1_protein :: Pearson 0.409434 NRMSE 0.338126 RMSE 0.482044 <br />
ANXA5_protein :: Pearson 0.394310 NRMSE 0.382422 RMSE 0.303880 <br />
CNDP2_protein :: Pearson 0.415911 NRMSE 0.321695 RMSE 0.278863 <br />
MAOA_protein :: Pearson 0.401913 NRMSE 0.422194 RMSE 1.088471 <br />
NDRG3_protein :: Pearson 0.446074 NRMSE 0.377281 RMSE 0.276354 <br />
NDRG4_protein :: Pearson 0.178633 NRMSE 0.471515 RMSE 1.285843 <br />
** Pearson Mean val :: 0.374379 <br />
** RMSE Mean val :: 0.565694<br />

### 환자 데이터 넣었을 때 

* selected_genes = ['PIK3CA', 'TP53', 'CDH1','GATA3', 'MAP3K1', 'SYNE1','MYC',"RAD21","EXT1","CCND1","NDRG1","COX6C"]
> <br />===  KNN & one gene - one target =====<br />
PIK3CA_protein :: Pearson 0.296237 NRMSE 0.254412 RMSE 0.296434 <br />
** Pearson Mean val :: 0.296237 <br />
** RMSE Mean val :: 0.307739 <br />
TP53_protein :: Pearson 0.362467 NRMSE 0.249056 RMSE 0.491091 <br />
** Pearson Mean val :: 0.362467 <br />
** RMSE Mean val :: 0.616246 <br />
CDH1_protein :: Pearson 0.338524 NRMSE 0.225707 RMSE 0.621746 <br />
** Pearson Mean val :: 0.338524 <br />
** RMSE Mean val :: 0.444534 <br />
GATA3_protein :: Pearson 0.416102 NRMSE 0.163224 RMSE 0.489019 <br />
** Pearson Mean val :: 0.416102 <br />
** RMSE Mean val :: 0.360214 <br />
MAP3K1_protein :: Pearson 0.264050 NRMSE 0.219278 RMSE 0.340203 <br />
** Pearson Mean val :: 0.264050 <br />
** RMSE Mean val :: 0.329678 <br />
SYNE1_protein :: Pearson 0.288978 NRMSE 0.231126 RMSE 0.282280 <br />
** Pearson Mean val :: 0.288978 <br />
** RMSE Mean val :: 0.239735 <br />
MYC_protein :: Pearson 0.360957 NRMSE 0.511163 RMSE 0.580825 <br />
** Pearson Mean val :: 0.360957 <br />
** RMSE Mean val :: 0.767426 <br />
RAD21_protein :: Pearson 0.316220 NRMSE 0.276721 RMSE 0.131482 <br />
** Pearson Mean val :: 0.316220 <br />
** RMSE Mean val :: 0.175504 <br />
EXT1_protein :: Pearson 0.134436 NRMSE 0.359328 RMSE 0.531496 <br />
** Pearson Mean val :: 0.134436 <br />
** RMSE Mean val :: 0.517323 <br />
CCND1_protein :: Pearson 0.373607 NRMSE 0.165513 RMSE 0.436819 <br />
** Pearson Mean val :: 0.373607 <br />
** RMSE Mean val :: 0.412779 <br />
NDRG1_protein :: Pearson 0.345069 NRMSE 0.225714 RMSE 0.427472 <br />
** Pearson Mean val :: 0.345069 <br />
** RMSE Mean val :: 0.399910 <br />
COX6C_protein :: Pearson 0.284517 NRMSE 0.264904 RMSE 0.588239 <br />
** Pearson Mean val :: 0.284517 <br />
** RMSE Mean val :: 0.528113 <br />
<br />===  KNN & many genes - one target ===== <br />
PIK3CA_protein :: Pearson 0.320966 NRMSE 0.450016 RMSE 0.474570 <br />
** Pearson Mean val :: 0.320966 <br />
** RMSE Mean val :: 0.421900 <br />
TP53_protein :: Pearson 0.071637 NRMSE 1.059178 RMSE 0.273922 <br />
** Pearson Mean val :: 0.071637 <br />
** RMSE Mean val :: 0.699219 <br />
CDH1_protein :: Pearson 0.242684 NRMSE 1.076785 RMSE 0.370573 <br />
** Pearson Mean val :: 0.242684 <br />
** RMSE Mean val :: 0.484993 <br />
GATA3_protein :: Pearson 0.558509 NRMSE 0.715177 RMSE 0.334369 <br />
** Pearson Mean val :: 0.558509 <br />
** RMSE Mean val :: 0.480125 <br />
MAP3K1_protein :: Pearson 0.086178 NRMSE 0.537480 RMSE 0.425304 <br />
** Pearson Mean val :: 0.086178 <br />
** RMSE Mean val :: 0.288339 <br />
SYNE1_protein :: Pearson 0.452968 NRMSE 0.438682 RMSE 0.337683 <br />
** Pearson Mean val :: 0.452968 <br />
** RMSE Mean val :: 0.289554 <br />
MYC_protein :: Pearson 0.068147 NRMSE 0.612735 RMSE 0.753726 <br />
** Pearson Mean val :: 0.068147 <br />
** RMSE Mean val :: 0.749882 <br />
RAD21_protein :: Pearson 0.544670 NRMSE 0.579191 RMSE 0.239372 <br />
** Pearson Mean val :: 0.544670 <br />
** RMSE Mean val :: 0.189095 <br />
EXT1_protein :: Pearson 0.446242 NRMSE 1.004134 RMSE 0.372323 <br />
** Pearson Mean val :: 0.446242 <br />
** RMSE Mean val :: 0.449635 <br />
CCND1_protein :: Pearson 0.342415 NRMSE 0.486487 RMSE 0.291709 <br />
** Pearson Mean val :: 0.342415 <br />
** RMSE Mean val :: 0.406756 <br />
NDRG1_protein :: Pearson 0.515603 NRMSE 0.368497 RMSE 0.270483 <br />
** Pearson Mean val :: 0.515603 <br />
** RMSE Mean val :: 0.411631 <br />
COX6C_protein :: Pearson -0.076460 NRMSE 0.992146 RMSE 0.966334 <br />
** Pearson Mean val :: -0.076460 <br />
** RMSE Mean val :: 1.013496 <br />
<br />===  KNN & many genes - many targets =====<br />
PIK3CA_protein :: Pearson -0.118577 NRMSE 0.519151 RMSE 0.548019 <br />
TP53_protein :: Pearson 0.174787 NRMSE 0.971577 RMSE 0.457158 <br />
CDH1_protein :: Pearson 0.295457 NRMSE 1.126319 RMSE 0.311447 <br />
GATA3_protein :: Pearson 0.148923 NRMSE 0.870194 RMSE 0.553458 <br />
MAP3K1_protein :: Pearson -0.071553 NRMSE 0.560069 RMSE 0.428521 <br />
SYNE1_protein :: Pearson 0.450377 NRMSE 0.434016 RMSE 0.292883 <br />
MYC_protein :: Pearson 0.073248 NRMSE 0.687967 RMSE 0.787328 <br />
RAD21_protein :: Pearson 0.555958 NRMSE 0.580301 RMSE 0.255519 <br />
EXT1_protein :: Pearson 0.163609 NRMSE 0.785972 RMSE 0.224642 <br />
CCND1_protein :: Pearson 0.366783 NRMSE 0.425278 RMSE 0.372778 <br />
NDRG1_protein :: Pearson 0.557339 NRMSE 0.342133 RMSE 0.308715 <br />
COX6C_protein :: Pearson 0.487151 NRMSE 0.751130 RMSE 0.568258 <br />
** Pearson Mean val :: 0.256958 <br />
** RMSE Mean val :: 0.483750<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
PIK3CA_protein :: Pearson 0.302371 NRMSE 0.266200 RMSE 0.323698 <br />
** Pearson Mean val :: 0.302371 <br />
** RMSE Mean val :: 0.318433 <br />
TP53_protein :: Pearson 0.314299 NRMSE 0.253311 RMSE 0.502981 <br />
** Pearson Mean val :: 0.314299 <br />
** RMSE Mean val :: 0.628252 <br />
CDH1_protein :: Pearson 0.317740 NRMSE 0.227012 RMSE 0.593100 <br />
** Pearson Mean val :: 0.317740 <br />
** RMSE Mean val :: 0.446704 <br />
GATA3_protein :: Pearson 0.420389 NRMSE 0.155998 RMSE 0.521405 <br />
** Pearson Mean val :: 0.420389 <br />
** RMSE Mean val :: 0.345591 <br />
MAP3K1_protein :: Pearson 0.253626 NRMSE 0.224131 RMSE 0.354400 <br />
** Pearson Mean val :: 0.253626 <br />
** RMSE Mean val :: 0.335499 <br />
SYNE1_protein :: Pearson 0.317745 NRMSE 0.231650 RMSE 0.303558 <br />
** Pearson Mean val :: 0.317745 <br />
** RMSE Mean val :: 0.244482 <br />
MYC_protein :: Pearson 0.420488 NRMSE 0.534309 RMSE 0.644340 <br />
** Pearson Mean val :: 0.420488 <br />
** RMSE Mean val :: 0.799710 <br />
RAD21_protein :: Pearson 0.319816 NRMSE 0.284824 RMSE 0.152833 <br />
** Pearson Mean val :: 0.319816 <br />
** RMSE Mean val :: 0.179908 <br />
EXT1_protein :: Pearson 0.259674 NRMSE 0.341365 RMSE 0.541289 <br />
** Pearson Mean val :: 0.259674 <br />
** RMSE Mean val :: 0.498211 <br />
CCND1_protein :: Pearson 0.364346 NRMSE 0.170807 RMSE 0.472066 <br />
** Pearson Mean val :: 0.364346 <br />
** RMSE Mean val :: 0.427346 <br />
NDRG1_protein :: Pearson 0.345230 NRMSE 0.229267 RMSE 0.440287 <br />
** Pearson Mean val :: 0.345230 <br />
** RMSE Mean val :: 0.405203 <br />
COX6C_protein :: Pearson 0.358493 NRMSE 0.272345 RMSE 0.551897 <br />
** Pearson Mean val :: 0.358493 <br />
** RMSE Mean val :: 0.542429 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
PIK3CA_protein :: Pearson 0.332053 NRMSE 0.463224 RMSE 0.468470 <br />
** Pearson Mean val :: 0.332053 <br />
** RMSE Mean val :: 0.434760 <br />
TP53_protein :: Pearson -0.046787 NRMSE 1.087456 RMSE 0.421946 <br />
** Pearson Mean val :: -0.046787 <br />
** RMSE Mean val :: 0.749446 <br />
CDH1_protein :: Pearson 0.441833 NRMSE 0.838266 RMSE 0.126690 <br />
** Pearson Mean val :: 0.441833 <br />
** RMSE Mean val :: 0.405318 <br />
GATA3_protein :: Pearson 0.571404 NRMSE 0.743564 RMSE 0.338180 <br />
** Pearson Mean val :: 0.571404 <br />
** RMSE Mean val :: 0.505836 <br />
MAP3K1_protein :: Pearson 0.384450 NRMSE 0.516660 RMSE 0.419859 <br />
** Pearson Mean val :: 0.384450 <br />
** RMSE Mean val :: 0.278975 <br />
SYNE1_protein :: Pearson 0.529535 NRMSE 0.392727 RMSE 0.259897 <br />
** Pearson Mean val :: 0.529535 <br />
** RMSE Mean val :: 0.271300 <br />
MYC_protein :: Pearson 0.346123 NRMSE 0.581122 RMSE 0.872059 <br />
** Pearson Mean val :: 0.346123 <br />
** RMSE Mean val :: 0.703037 <br />
RAD21_protein :: Pearson 0.411731 NRMSE 0.657365 RMSE 0.285153 <br />
** Pearson Mean val :: 0.411731 <br />
** RMSE Mean val :: 0.214562 <br />
EXT1_protein :: Pearson 0.329467 NRMSE 1.076934 RMSE 0.312058 <br />
** Pearson Mean val :: 0.329467 <br />
** RMSE Mean val :: 0.479281 <br />
CCND1_protein :: Pearson 0.571897 NRMSE 0.383884 RMSE 0.344861 <br />
** Pearson Mean val :: 0.571897 <br />
** RMSE Mean val :: 0.369689 <br />
NDRG1_protein :: Pearson 0.555291 NRMSE 0.378073 RMSE 0.233649 <br />
** Pearson Mean val :: 0.555291 <br />
** RMSE Mean val :: 0.401866 <br />
COX6C_protein :: Pearson 0.027871 NRMSE 0.902558 RMSE 0.732310 <br />
** Pearson Mean val :: 0.027871 <br />
** RMSE Mean val :: 0.935815 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
PIK3CA_protein :: Pearson -0.124401 NRMSE 0.514267 RMSE 0.577210 <br />
TP53_protein :: Pearson 0.063280 NRMSE 1.038903 RMSE 0.474146 <br />
CDH1_protein :: Pearson 0.255714 NRMSE 0.991598 RMSE 0.286166 <br />
GATA3_protein :: Pearson 0.345828 NRMSE 0.838934 RMSE 0.428772 <br />
MAP3K1_protein :: Pearson 0.157086 NRMSE 0.490339 RMSE 0.504817 <br />
SYNE1_protein :: Pearson 0.597147 NRMSE 0.381965 RMSE 0.200112 <br />
MYC_protein :: Pearson 0.386967 NRMSE 0.589798 RMSE 0.842053 <br />
RAD21_protein :: Pearson 0.320200 NRMSE 0.657189 RMSE 0.232359 <br />
EXT1_protein :: Pearson 0.368791 NRMSE 0.968892 RMSE 0.314578 <br />
CCND1_protein :: Pearson 0.352117 NRMSE 0.461756 RMSE 0.355313 <br />
NDRG1_protein :: Pearson 0.567377 NRMSE 0.285564 RMSE 0.086133 <br />
COX6C_protein :: Pearson -0.243699 NRMSE 0.923966 RMSE 0.760216 <br />
** Pearson Mean val :: 0.253867 <br />
** RMSE Mean val :: 0.489287<br />

* test(['PIK3CA', 'APPL1', 'PIK3R3', 'PIK3R1' ,'PIK3R2'])
> <br />===  KNN & one gene - one target =====<br />
PIK3CA_protein :: Pearson 0.371492 NRMSE 0.274540 RMSE 0.354094 <br />
** Pearson Mean val :: 0.371492 <br />
** RMSE Mean val :: 0.318921 <br />
APPL1_protein :: Pearson 0.331414 NRMSE 0.206545 RMSE 0.207256 <br />
** Pearson Mean val :: 0.331414 <br />
** RMSE Mean val :: 0.198678 <br />
PIK3R3_protein :: Pearson 0.276232 NRMSE 0.345234 RMSE 0.729889 <br />
** Pearson Mean val :: 0.276232 <br />
** RMSE Mean val :: 0.569502 <br />
PIK3R1_protein :: Pearson 0.348464 NRMSE 0.227066 RMSE 0.196183 <br />
** Pearson Mean val :: 0.348464 <br />
** RMSE Mean val :: 0.223412 <br />
PIK3R2_protein :: Pearson 0.302969 NRMSE 0.246553 RMSE 0.226090 <br />
** Pearson Mean val :: 0.302969 <br />
** RMSE Mean val :: 0.210558 <br />
<br />===  KNN & many genes - one target ===== <br />
PIK3CA_protein :: Pearson 0.342351 NRMSE 0.320915 RMSE 0.418733 <br />
** Pearson Mean val :: 0.342351 <br />
** RMSE Mean val :: 0.318435 <br />
APPL1_protein :: Pearson 0.345526 NRMSE 0.246323 RMSE 0.159812 <br />
** Pearson Mean val :: 0.345526 <br />
** RMSE Mean val :: 0.188186 <br />
PIK3R3_protein :: Pearson 0.136750 NRMSE 0.280096 RMSE 0.804407 <br />
** Pearson Mean val :: 0.136750 <br />
** RMSE Mean val :: 0.491743 <br />
PIK3R1_protein :: Pearson 0.330248 NRMSE 0.271473 RMSE 0.272086 <br />
** Pearson Mean val :: 0.330248 <br />
** RMSE Mean val :: 0.247512 <br />
PIK3R2_protein :: Pearson 0.369793 NRMSE 0.302801 RMSE 0.172648 <br />
** Pearson Mean val :: 0.369793 <br />
** RMSE Mean val :: 0.191213 <br />
<br />===  KNN & many genes - many targets =====<br />
PIK3CA_protein :: Pearson 0.324761 NRMSE 0.300464 RMSE 0.415420 <br />
APPL1_protein :: Pearson 0.325109 NRMSE 0.265792 RMSE 0.157387 <br />
PIK3R3_protein :: Pearson 0.179638 NRMSE 0.285733 RMSE 0.751018 <br />
PIK3R1_protein :: Pearson 0.238770 NRMSE 0.269770 RMSE 0.292292 <br />
PIK3R2_protein :: Pearson 0.230139 NRMSE 0.297921 RMSE 0.157067 <br />
** Pearson Mean val :: 0.259683 <br />
** RMSE Mean val :: 0.287432<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
PIK3CA_protein :: Pearson 0.271309 NRMSE 0.251769 RMSE 0.308834 <br />
** Pearson Mean val :: 0.271309 <br />
** RMSE Mean val :: 0.302549 <br />
APPL1_protein :: Pearson 0.327389 NRMSE 0.210930 RMSE 0.200710 <br />
** Pearson Mean val :: 0.327389 <br />
** RMSE Mean val :: 0.201798 <br />
PIK3R3_protein :: Pearson 0.170065 NRMSE 0.341816 RMSE 0.767016 <br />
** Pearson Mean val :: 0.170065 <br />
** RMSE Mean val :: 0.568881 <br />
PIK3R1_protein :: Pearson 0.316787 NRMSE 0.236366 RMSE 0.211257 <br />
** Pearson Mean val :: 0.316787 <br />
** RMSE Mean val :: 0.233638 <br />
PIK3R2_protein :: Pearson 0.345037 NRMSE 0.245363 RMSE 0.219608 <br />
** Pearson Mean val :: 0.345037 <br />
** RMSE Mean val :: 0.210210 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
PIK3CA_protein :: Pearson 0.325133 NRMSE 0.306540 RMSE 0.362768 <br />
** Pearson Mean val :: 0.325133 <br />
** RMSE Mean val :: 0.295033 <br />
APPL1_protein :: Pearson 0.367735 NRMSE 0.232901 RMSE 0.145499 <br />
** Pearson Mean val :: 0.367735 <br />
** RMSE Mean val :: 0.178698 <br />
PIK3R3_protein :: Pearson 0.261554 NRMSE 0.277646 RMSE 0.814307 <br />
** Pearson Mean val :: 0.261554 <br />
** RMSE Mean val :: 0.494692 <br />
PIK3R1_protein :: Pearson 0.334679 NRMSE 0.259059 RMSE 0.271112 <br />
** Pearson Mean val :: 0.334679 <br />
** RMSE Mean val :: 0.238151 <br />
PIK3R2_protein :: Pearson 0.289167 NRMSE 0.307155 RMSE 0.179296 <br />
** Pearson Mean val :: 0.289167 <br />
** RMSE Mean val :: 0.193669 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
PIK3CA_protein :: Pearson 0.252673 NRMSE 0.285194 RMSE 0.403406 <br />
APPL1_protein :: Pearson 0.320018 NRMSE 0.263159 RMSE 0.141515 <br />
PIK3R3_protein :: Pearson 0.319385 NRMSE 0.277818 RMSE 0.714836 <br />
PIK3R1_protein :: Pearson 0.318223 NRMSE 0.273300 RMSE 0.284843 <br />
PIK3R2_protein :: Pearson 0.199330 NRMSE 0.273899 RMSE 0.145097 <br />
** Pearson Mean val :: 0.281926 <br />
** RMSE Mean val :: 0.281238<br />

* test(['TP53','RFWD2','MYB','MDM2','MDM4','PML'])
> <br />===  KNN & one gene - one target =====<br />
TP53_protein :: Pearson 0.335681 NRMSE 0.256303 RMSE 0.509374 <br />
** Pearson Mean val :: 0.335681 <br />
** RMSE Mean val :: 0.634095 <br />
RFWD2_protein :: Pearson 0.353111 NRMSE 0.282171 RMSE 0.292016 <br />
** Pearson Mean val :: 0.353111 <br />
** RMSE Mean val :: 0.288409 <br />
MYB_protein :: Pearson 0.364627 NRMSE 0.288108 RMSE 0.556542 <br />
** Pearson Mean val :: 0.364627 <br />
** RMSE Mean val :: 0.607229 <br />
MDM2_protein :: Pearson 0.347441 NRMSE 0.375270 RMSE 0.720541 <br />
** Pearson Mean val :: 0.347441 <br />
** RMSE Mean val :: 1.330205 <br />
MDM4_protein :: Pearson 0.344774 NRMSE 0.270357 RMSE 0.535214 <br />
** Pearson Mean val :: 0.344774 <br />
** RMSE Mean val :: 0.589338 <br />
PML_protein :: Pearson 0.328685 NRMSE 0.205633 RMSE 0.203039 <br />
** Pearson Mean val :: 0.328685 <br />
** RMSE Mean val :: 0.207370 <br />
<br />===  KNN & many genes - one target ===== <br />
TP53_protein :: Pearson 0.423899 NRMSE 0.676352 RMSE 0.439650 <br />
** Pearson Mean val :: 0.423899 <br />
** RMSE Mean val :: 0.985952 <br />
RFWD2_protein :: Pearson 0.016434 NRMSE 0.982320 RMSE 0.491376 <br />
** Pearson Mean val :: 0.016434 <br />
** RMSE Mean val :: 0.288560 <br />
MYB_protein :: Pearson 0.236423 NRMSE 0.695645 RMSE 0.489304 <br />
** Pearson Mean val :: 0.236423 <br />
** RMSE Mean val :: 0.774677 <br />
MDM2_protein :: Pearson -0.028951 NRMSE 1.097617 RMSE 0.881588 <br />
** Pearson Mean val :: -0.028951 <br />
** RMSE Mean val :: 1.402010 <br />
MDM4_protein :: Pearson 0.074362 NRMSE 0.742074 RMSE 0.767240 <br />
** Pearson Mean val :: 0.074362 <br />
** RMSE Mean val :: 0.438776 <br />
PML_protein :: Pearson 0.088716 NRMSE 0.977338 RMSE 0.485496 <br />
** Pearson Mean val :: 0.088716 <br />
** RMSE Mean val :: 0.430745 <br />
<br />===  KNN & many genes - many targets =====<br />
TP53_protein :: Pearson 0.144114 NRMSE 0.671191 RMSE 0.532437 <br />
RFWD2_protein :: Pearson -0.030011 NRMSE 0.990924 RMSE 0.454245 <br />
MYB_protein :: Pearson 0.324593 NRMSE 0.696923 RMSE 0.460757 <br />
MDM2_protein :: Pearson 0.204303 NRMSE 0.866479 RMSE 0.384409 <br />
MDM4_protein :: Pearson 0.000372 NRMSE 0.960496 RMSE 0.808074 <br />
PML_protein :: Pearson 0.185795 NRMSE 0.864395 RMSE 0.411652 <br />
** Pearson Mean val :: 0.138194 <br />
** RMSE Mean val :: 0.678791<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
TP53_protein :: Pearson 0.311764 NRMSE 0.258066 RMSE 0.535231 <br />
** Pearson Mean val :: 0.311764 <br />
** RMSE Mean val :: 0.638410 <br />
RFWD2_protein :: Pearson 0.256032 NRMSE 0.286807 RMSE 0.323313 <br />
** Pearson Mean val :: 0.256032 <br />
** RMSE Mean val :: 0.292300 <br />
MYB_protein :: Pearson 0.339906 NRMSE 0.288291 RMSE 0.552837 <br />
** Pearson Mean val :: 0.339906 <br />
** RMSE Mean val :: 0.613653 <br />
MDM2_protein :: Pearson 0.234846 NRMSE 0.376925 RMSE 0.823502 <br />
** Pearson Mean val :: 0.234846 <br />
** RMSE Mean val :: 1.286430 <br />
MDM4_protein :: Pearson 0.373953 NRMSE 0.270151 RMSE 0.639943 <br />
** Pearson Mean val :: 0.373953 <br />
** RMSE Mean val :: 0.595827 <br />
PML_protein :: Pearson 0.308152 NRMSE 0.211028 RMSE 0.209597 <br />
** Pearson Mean val :: 0.308152 <br />
** RMSE Mean val :: 0.214154 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
/usr/local/lib/python3.6/site-packages/scipy/stats/stats.py:3031: RuntimeWarning: invalid value encountered in double_scalars
  prob = _betai(0.5*df, 0.5, df/(df+t_squared))
TP53_protein :: Pearson nan NRMSE 0.633119 RMSE 0.505281 <br />
** Pearson Mean val :: nan <br />
** RMSE Mean val :: 0.932119 <br />
RFWD2_protein :: Pearson 0.141532 NRMSE 0.821704 RMSE 0.504035 <br />
** Pearson Mean val :: 0.141532 <br />
** RMSE Mean val :: 0.252413 <br />
MYB_protein :: Pearson 0.435429 NRMSE 0.776219 RMSE 0.702127 <br />
** Pearson Mean val :: 0.435429 <br />
** RMSE Mean val :: 0.858187 <br />
MDM2_protein :: Pearson 0.310979 NRMSE 0.732858 RMSE 0.276684 <br />
** Pearson Mean val :: 0.310979 <br />
** RMSE Mean val :: 1.127654 <br />
/usr/local/lib/python3.6/site-packages/scipy/stats/stats.py:3031: RuntimeWarning: invalid value encountered in double_scalars
  prob = _betai(0.5*df, 0.5, df/(df+t_squared))
MDM4_protein :: Pearson nan NRMSE 0.423928 RMSE 0.768805 <br />
** Pearson Mean val :: nan <br />
** RMSE Mean val :: 0.377690 <br />
/usr/local/lib/python3.6/site-packages/scipy/stats/stats.py:3031: RuntimeWarning: invalid value encountered in double_scalars
  prob = _betai(0.5*df, 0.5, df/(df+t_squared))
PML_protein :: Pearson nan NRMSE 0.960729 RMSE 0.651199 <br />
** Pearson Mean val :: nan <br />
** RMSE Mean val :: 0.420557 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
TP53_protein :: Pearson 0.281781 NRMSE 0.685041 RMSE 0.734128 <br />
RFWD2_protein :: Pearson 0.068402 NRMSE 1.062282 RMSE 0.449483 <br />
MYB_protein :: Pearson 0.093733 NRMSE 0.703447 RMSE 0.457661 <br />
MDM2_protein :: Pearson 0.196230 NRMSE 0.808862 RMSE 0.592717 <br />
MDM4_protein :: Pearson nan NRMSE 0.991040 RMSE 0.809469 <br />
PML_protein :: Pearson nan NRMSE 0.865003 RMSE 0.441387 <br />
** Pearson Mean val :: nan <br />
** RMSE Mean val :: 0.693274<br />

* test(['CDH1','EGFR','PTPRM','CTNNB1'])
> <br />===  KNN & one gene - one target =====<br />
CDH1_protein :: Pearson 0.336845 NRMSE 0.218726 RMSE 0.573010 <br />
** Pearson Mean val :: 0.336845 <br />
** RMSE Mean val :: 0.436218 <br />
EGFR_protein :: Pearson 0.342955 NRMSE 0.172227 RMSE 0.366142 <br />
** Pearson Mean val :: 0.342955 <br />
** RMSE Mean val :: 0.480437 <br />
PTPRM_protein :: Pearson 0.289668 NRMSE 0.270991 RMSE 0.409597 <br />
** Pearson Mean val :: 0.289668 <br />
** RMSE Mean val :: 0.363825 <br />
CTNNB1_protein :: Pearson 0.340855 NRMSE 0.269055 RMSE 0.499692 <br />
** Pearson Mean val :: 0.340855 <br />
** RMSE Mean val :: 0.411245 <br />
<br />===  KNN & many genes - one target ===== <br />
CDH1_protein :: Pearson 0.323319 NRMSE 0.197335 RMSE 0.325806 <br />
** Pearson Mean val :: 0.323319 <br />
** RMSE Mean val :: 0.393222 <br />
EGFR_protein :: Pearson 0.349733 NRMSE 0.206803 RMSE 0.438822 <br />
** Pearson Mean val :: 0.349733 <br />
** RMSE Mean val :: 0.471123 <br />
PTPRM_protein :: Pearson 0.294907 NRMSE 0.259006 RMSE 0.368622 <br />
** Pearson Mean val :: 0.294907 <br />
** RMSE Mean val :: 0.346026 <br />
CTNNB1_protein :: Pearson 0.378793 NRMSE 0.191889 RMSE 0.253733 <br />
** Pearson Mean val :: 0.378793 <br />
** RMSE Mean val :: 0.287750 <br />
<br />===  KNN & many genes - many targets =====<br />
CDH1_protein :: Pearson 0.341611 NRMSE 0.223829 RMSE 0.474733 <br />
EGFR_protein :: Pearson 0.367600 NRMSE 0.211647 RMSE 0.437001 <br />
PTPRM_protein :: Pearson 0.336895 NRMSE 0.267695 RMSE 0.352698 <br />
CTNNB1_protein :: Pearson 0.357610 NRMSE 0.258486 RMSE 0.400121 <br />
** Pearson Mean val :: 0.350929 <br />
** RMSE Mean val :: 0.423992<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
CDH1_protein :: Pearson 0.338703 NRMSE 0.222127 RMSE 0.598283 <br />
** Pearson Mean val :: 0.338703 <br />
** RMSE Mean val :: 0.438640 <br />
EGFR_protein :: Pearson 0.355352 NRMSE 0.169682 RMSE 0.366452 <br />
** Pearson Mean val :: 0.355352 <br />
** RMSE Mean val :: 0.470270 <br />
PTPRM_protein :: Pearson 0.294570 NRMSE 0.253150 RMSE 0.372017 <br />
** Pearson Mean val :: 0.294570 <br />
** RMSE Mean val :: 0.336806 <br />
CTNNB1_protein :: Pearson 0.337388 NRMSE 0.258784 RMSE 0.481696 <br />
** Pearson Mean val :: 0.337388 <br />
** RMSE Mean val :: 0.393582 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
CDH1_protein :: Pearson 0.336856 NRMSE 0.196582 RMSE 0.327279 <br />
** Pearson Mean val :: 0.336856 <br />
** RMSE Mean val :: 0.391259 <br />
EGFR_protein :: Pearson 0.347441 NRMSE 0.207671 RMSE 0.495647 <br />
** Pearson Mean val :: 0.347441 <br />
** RMSE Mean val :: 0.473026 <br />
PTPRM_protein :: Pearson 0.274849 NRMSE 0.251821 RMSE 0.368781 <br />
** Pearson Mean val :: 0.274849 <br />
** RMSE Mean val :: 0.336662 <br />
CTNNB1_protein :: Pearson 0.373457 NRMSE 0.186008 RMSE 0.279870 <br />
** Pearson Mean val :: 0.373457 <br />
** RMSE Mean val :: 0.287112 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
CDH1_protein :: Pearson 0.318519 NRMSE 0.225742 RMSE 0.441682 <br />
EGFR_protein :: Pearson 0.342823 NRMSE 0.214435 RMSE 0.416675 <br />
PTPRM_protein :: Pearson 0.245550 NRMSE 0.272085 RMSE 0.364372 <br />
CTNNB1_protein :: Pearson 0.357631 NRMSE 0.254525 RMSE 0.338512 <br />
** Pearson Mean val :: 0.316131 <br />
** RMSE Mean val :: 0.424835<br />

* test(['GATA3','NR2F2','JUNB'])
> <br />===  KNN & one gene - one target =====<br />
GATA3_protein :: Pearson 0.416455 NRMSE 0.160048 RMSE 0.485645 <br />
** Pearson Mean val :: 0.416455 <br />
** RMSE Mean val :: 0.351727 <br />
NR2F2_protein :: Pearson 0.307502 NRMSE 0.245665 RMSE 0.482821 <br />
** Pearson Mean val :: 0.307502 <br />
** RMSE Mean val :: 0.522056 <br />
JUNB_protein :: Pearson 0.343488 NRMSE 0.237865 RMSE 0.446724 <br />
** Pearson Mean val :: 0.343488 <br />
** RMSE Mean val :: 0.357435 <br />
<br />===  KNN & many genes - one target ===== <br />
GATA3_protein :: Pearson 0.412280 NRMSE 0.166473 RMSE 0.483432 <br />
** Pearson Mean val :: 0.412280 <br />
** RMSE Mean val :: 0.368427 <br />
NR2F2_protein :: Pearson 0.358124 NRMSE 0.258429 RMSE 0.539430 <br />
** Pearson Mean val :: 0.358124 <br />
** RMSE Mean val :: 0.548427 <br />
JUNB_protein :: Pearson 0.304030 NRMSE 0.237442 RMSE 0.397956 <br />
** Pearson Mean val :: 0.304030 <br />
** RMSE Mean val :: 0.354666 <br />
<br />===  KNN & many genes - many targets =====<br />
GATA3_protein :: Pearson 0.413819 NRMSE 0.159801 RMSE 0.501461 <br />
NR2F2_protein :: Pearson 0.363232 NRMSE 0.276608 RMSE 0.562636 <br />
JUNB_protein :: Pearson 0.261583 NRMSE 0.228970 RMSE 0.382152 <br />
** Pearson Mean val :: 0.346211 <br />
** RMSE Mean val :: 0.426838<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
GATA3_protein :: Pearson 0.417563 NRMSE 0.159568 RMSE 0.493245 <br />
** Pearson Mean val :: 0.417563 <br />
** RMSE Mean val :: 0.352068 <br />
NR2F2_protein :: Pearson 0.316229 NRMSE 0.249437 RMSE 0.460832 <br />
** Pearson Mean val :: 0.316229 <br />
** RMSE Mean val :: 0.524108 <br />
JUNB_protein :: Pearson 0.335674 NRMSE 0.244798 RMSE 0.460392 <br />
** Pearson Mean val :: 0.335674 <br />
** RMSE Mean val :: 0.368564 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
GATA3_protein :: Pearson 0.418146 NRMSE 0.160229 RMSE 0.479915 <br />
** Pearson Mean val :: 0.418146 <br />
** RMSE Mean val :: 0.353632 <br />
NR2F2_protein :: Pearson 0.336230 NRMSE 0.246391 RMSE 0.476518 <br />
** Pearson Mean val :: 0.336230 <br />
** RMSE Mean val :: 0.521727 <br />
JUNB_protein :: Pearson 0.278360 NRMSE 0.228862 RMSE 0.409923 <br />
** Pearson Mean val :: 0.278360 <br />
** RMSE Mean val :: 0.345991 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
GATA3_protein :: Pearson 0.412731 NRMSE 0.162605 RMSE 0.509988 <br />
NR2F2_protein :: Pearson 0.309597 NRMSE 0.260301 RMSE 0.542484 <br />
JUNB_protein :: Pearson 0.271713 NRMSE 0.226211 RMSE 0.417518 <br />
** Pearson Mean val :: 0.331347 <br />
** RMSE Mean val :: 0.420599<br />

* test(['MAP3K1','HRAS','MAP2K4','CDC42'])
> <br />===  KNN & one gene - one target =====<br />
MAP3K1_protein :: Pearson 0.296629 NRMSE 0.226303 RMSE 0.323404 <br />
** Pearson Mean val :: 0.296629 <br />
** RMSE Mean val :: 0.340072 <br />
HRAS_protein :: Pearson 0.339396 NRMSE 0.287038 RMSE 0.449338 <br />
** Pearson Mean val :: 0.339396 <br />
** RMSE Mean val :: 0.406752 <br />
MAP2K4_protein :: Pearson 0.298749 NRMSE 0.236520 RMSE 0.469213 <br />
** Pearson Mean val :: 0.298749 <br />
** RMSE Mean val :: 0.316269 <br />
CDC42_protein :: Pearson 0.249145 NRMSE 0.300358 RMSE 0.335115 <br />
** Pearson Mean val :: 0.249145 <br />
** RMSE Mean val :: 0.259538 <br />
<br />===  KNN & many genes - one target ===== <br />
MAP3K1_protein :: Pearson 0.325640 NRMSE 0.250064 RMSE 0.279115 <br />
** Pearson Mean val :: 0.325640 <br />
** RMSE Mean val :: 0.329279 <br />
HRAS_protein :: Pearson 0.166702 NRMSE 0.303909 RMSE 0.436240 <br />
** Pearson Mean val :: 0.166702 <br />
** RMSE Mean val :: 0.429583 <br />
MAP2K4_protein :: Pearson 0.332707 NRMSE 0.220194 RMSE 0.301379 <br />
** Pearson Mean val :: 0.332707 <br />
** RMSE Mean val :: 0.278544 <br />
CDC42_protein :: Pearson 0.284163 NRMSE 0.328292 RMSE 0.299160 <br />
** Pearson Mean val :: 0.284163 <br />
** RMSE Mean val :: 0.307716 <br />
<br />===  KNN & many genes - many targets =====<br />
MAP3K1_protein :: Pearson 0.358073 NRMSE 0.271252 RMSE 0.336499 <br />
HRAS_protein :: Pearson 0.220048 NRMSE 0.305736 RMSE 0.412589 <br />
MAP2K4_protein :: Pearson 0.329028 NRMSE 0.210882 RMSE 0.198746 <br />
CDC42_protein :: Pearson 0.231279 NRMSE 0.317787 RMSE 0.278450 <br />
** Pearson Mean val :: 0.284607 <br />
** RMSE Mean val :: 0.337779<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
MAP3K1_protein :: Pearson 0.291028 NRMSE 0.227884 RMSE 0.336552 <br />
** Pearson Mean val :: 0.291028 <br />
** RMSE Mean val :: 0.342942 <br />
HRAS_protein :: Pearson 0.333755 NRMSE 0.294657 RMSE 0.455527 <br />
** Pearson Mean val :: 0.333755 <br />
** RMSE Mean val :: 0.413245 <br />
MAP2K4_protein :: Pearson 0.298484 NRMSE 0.231982 RMSE 0.486219 <br />
** Pearson Mean val :: 0.298484 <br />
** RMSE Mean val :: 0.314048 <br />
CDC42_protein :: Pearson 0.318916 NRMSE 0.300260 RMSE 0.329844 <br />
** Pearson Mean val :: 0.318916 <br />
** RMSE Mean val :: 0.263216 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
MAP3K1_protein :: Pearson 0.357931 NRMSE 0.248341 RMSE 0.315328 <br />
** Pearson Mean val :: 0.357931 <br />
** RMSE Mean val :: 0.324828 <br />
HRAS_protein :: Pearson 0.344218 NRMSE 0.282112 RMSE 0.429828 <br />
** Pearson Mean val :: 0.344218 <br />
** RMSE Mean val :: 0.395773 <br />
MAP2K4_protein :: Pearson 0.313617 NRMSE 0.214898 RMSE 0.253582 <br />
** Pearson Mean val :: 0.313617 <br />
** RMSE Mean val :: 0.270333 <br />
CDC42_protein :: Pearson 0.386030 NRMSE 0.328072 RMSE 0.273011 <br />
** Pearson Mean val :: 0.386030 <br />
** RMSE Mean val :: 0.309589 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
MAP3K1_protein :: Pearson 0.359471 NRMSE 0.257659 RMSE 0.319717 <br />
HRAS_protein :: Pearson 0.138535 NRMSE 0.301177 RMSE 0.446676 <br />
MAP2K4_protein :: Pearson 0.329305 NRMSE 0.221339 RMSE 0.252495 <br />
CDC42_protein :: Pearson 0.172959 NRMSE 0.311969 RMSE 0.272758 <br />
** Pearson Mean val :: 0.250068 <br />
** RMSE Mean val :: 0.334346<br />

* test(['SYNE1','SUN1','SUN2','SYNE2','NDE1','TERF2'])
> <br />===  KNN & one gene - one target =====<br />
SYNE1_protein :: Pearson 0.331169 NRMSE 0.236735 RMSE 0.304117 <br />
** Pearson Mean val :: 0.331169 <br />
** RMSE Mean val :: 0.248069 <br />
SUN1_protein :: Pearson 0.290225 NRMSE 0.254168 RMSE 0.277835 <br />
** Pearson Mean val :: 0.290225 <br />
** RMSE Mean val :: 0.339144 <br />
SUN2_protein :: Pearson 0.316456 NRMSE 0.261926 RMSE 0.405652 <br />
** Pearson Mean val :: 0.316456 <br />
** RMSE Mean val :: 0.394636 <br />
SYNE2_protein :: Pearson 0.333846 NRMSE 0.233691 RMSE 0.213616 <br />
** Pearson Mean val :: 0.333846 <br />
** RMSE Mean val :: 0.266354 <br />
NDE1_protein :: Pearson 0.191746 NRMSE 0.275395 RMSE 0.258336 <br />
** Pearson Mean val :: 0.191746 <br />
** RMSE Mean val :: 0.254488 <br />
TERF2_protein :: Pearson 0.302944 NRMSE 0.205632 RMSE 0.169882 <br />
** Pearson Mean val :: 0.302944 <br />
** RMSE Mean val :: 0.192012 <br />
<br />===  KNN & many genes - one target ===== <br />
SYNE1_protein :: Pearson 0.308121 NRMSE 0.237137 RMSE 0.281178 <br />
** Pearson Mean val :: 0.308121 <br />
** RMSE Mean val :: 0.246228 <br />
SUN1_protein :: Pearson 0.298473 NRMSE 0.221587 RMSE 0.304818 <br />
** Pearson Mean val :: 0.298473 <br />
** RMSE Mean val :: 0.294704 <br />
SUN2_protein :: Pearson 0.326469 NRMSE 0.215659 RMSE 0.326243 <br />
** Pearson Mean val :: 0.326469 <br />
** RMSE Mean val :: 0.325384 <br />
SYNE2_protein :: Pearson 0.274328 NRMSE 0.223968 RMSE 0.255105 <br />
** Pearson Mean val :: 0.274328 <br />
** RMSE Mean val :: 0.257583 <br />
NDE1_protein :: Pearson 0.383218 NRMSE 0.252212 RMSE 0.219512 <br />
** Pearson Mean val :: 0.383218 <br />
** RMSE Mean val :: 0.232816 <br />
TERF2_protein :: Pearson 0.287042 NRMSE 0.209382 RMSE 0.166612 <br />
** Pearson Mean val :: 0.287042 <br />
** RMSE Mean val :: 0.197584 <br />
<br />===  KNN & many genes - many targets =====<br />
SYNE1_protein :: Pearson 0.340153 NRMSE 0.248742 RMSE 0.291506 <br />
SUN1_protein :: Pearson 0.263914 NRMSE 0.252934 RMSE 0.309607 <br />
SUN2_protein :: Pearson 0.276409 NRMSE 0.240563 RMSE 0.359079 <br />
SYNE2_protein :: Pearson 0.289701 NRMSE 0.227883 RMSE 0.197363 <br />
NDE1_protein :: Pearson 0.052703 NRMSE 0.266458 RMSE 0.200136 <br />
TERF2_protein :: Pearson 0.260178 NRMSE 0.231276 RMSE 0.203263 <br />
** Pearson Mean val :: 0.247176 <br />
** RMSE Mean val :: 0.281073<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
SYNE1_protein :: Pearson 0.321826 NRMSE 0.252227 RMSE 0.305577 <br />
** Pearson Mean val :: 0.321826 <br />
** RMSE Mean val :: 0.263311 <br />
SUN1_protein :: Pearson 0.287319 NRMSE 0.249370 RMSE 0.264580 <br />
** Pearson Mean val :: 0.287319 <br />
** RMSE Mean val :: 0.332234 <br />
SUN2_protein :: Pearson 0.265641 NRMSE 0.242928 RMSE 0.404612 <br />
** Pearson Mean val :: 0.265641 <br />
** RMSE Mean val :: 0.366915 <br />
SYNE2_protein :: Pearson 0.313792 NRMSE 0.231172 RMSE 0.220303 <br />
** Pearson Mean val :: 0.313792 <br />
** RMSE Mean val :: 0.263728 <br />
NDE1_protein :: Pearson 0.241365 NRMSE 0.260258 RMSE 0.244195 <br />
** Pearson Mean val :: 0.241365 <br />
** RMSE Mean val :: 0.240860 <br />
TERF2_protein :: Pearson 0.316415 NRMSE 0.199499 RMSE 0.182635 <br />
** Pearson Mean val :: 0.316415 <br />
** RMSE Mean val :: 0.186116 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
SYNE1_protein :: Pearson 0.276460 NRMSE 0.245937 RMSE 0.272596 <br />
** Pearson Mean val :: 0.276460 <br />
** RMSE Mean val :: 0.255933 <br />
SUN1_protein :: Pearson 0.313816 NRMSE 0.217120 RMSE 0.310356 <br />
** Pearson Mean val :: 0.313816 <br />
** RMSE Mean val :: 0.288098 <br />
SUN2_protein :: Pearson 0.264384 NRMSE 0.226732 RMSE 0.355857 <br />
** Pearson Mean val :: 0.264384 <br />
** RMSE Mean val :: 0.344344 <br />
SYNE2_protein :: Pearson 0.279259 NRMSE 0.227864 RMSE 0.227574 <br />
** Pearson Mean val :: 0.279259 <br />
** RMSE Mean val :: 0.260803 <br />
NDE1_protein :: Pearson 0.276192 NRMSE 0.245696 RMSE 0.196807 <br />
** Pearson Mean val :: 0.276192 <br />
** RMSE Mean val :: 0.230280 <br />
TERF2_protein :: Pearson 0.302040 NRMSE 0.202943 RMSE 0.167785 <br />
** Pearson Mean val :: 0.302040 <br />
** RMSE Mean val :: 0.191561 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
SYNE1_protein :: Pearson 0.327804 NRMSE 0.256189 RMSE 0.296978 <br />
SUN1_protein :: Pearson 0.268908 NRMSE 0.251760 RMSE 0.308935 <br />
SUN2_protein :: Pearson 0.261461 NRMSE 0.247629 RMSE 0.376011 <br />
SYNE2_protein :: Pearson 0.271964 NRMSE 0.222943 RMSE 0.224107 <br />
NDE1_protein :: Pearson 0.007696 NRMSE 0.270401 RMSE 0.186950 <br />
TERF2_protein :: Pearson 0.274901 NRMSE 0.235067 RMSE 0.205375 <br />
** Pearson Mean val :: 0.235455 <br />
** RMSE Mean val :: 0.283762<br />

* test(['MYC','MAX','BCAT1','DDX18','MINA','ETV3'])
> <br />===  KNN & one gene - one target =====<br />
MYC_protein :: Pearson 0.415811 NRMSE 0.479620 RMSE 0.505454 <br />
** Pearson Mean val :: 0.415811 <br />
** RMSE Mean val :: 0.724874 <br />
MAX_protein :: Pearson 0.337665 NRMSE 0.261393 RMSE 0.333567 <br />
** Pearson Mean val :: 0.337665 <br />
** RMSE Mean val :: 0.372642 <br />
BCAT1_protein :: Pearson 0.339996 NRMSE 0.227999 RMSE 0.702517 <br />
** Pearson Mean val :: 0.339996 <br />
** RMSE Mean val :: 0.501975 <br />
DDX18_protein :: Pearson 0.305413 NRMSE 0.232071 RMSE 0.257517 <br />
** Pearson Mean val :: 0.305413 <br />
** RMSE Mean val :: 0.264182 <br />
MINA_protein :: Pearson 0.365033 NRMSE 0.155850 RMSE 0.320237 <br />
** Pearson Mean val :: 0.365033 <br />
** RMSE Mean val :: 0.329193 <br />
ETV3_protein :: Pearson 0.373968 NRMSE 0.311215 RMSE 0.363529 <br />
** Pearson Mean val :: 0.373968 <br />
** RMSE Mean val :: 0.541191 <br />
<br />===  KNN & many genes - one target ===== <br />
MYC_protein :: Pearson 0.473637 NRMSE 0.377706 RMSE 0.364318 <br />
** Pearson Mean val :: 0.473637 <br />
** RMSE Mean val :: 0.572410 <br />
MAX_protein :: Pearson 0.397984 NRMSE 0.546206 RMSE 0.530583 <br />
** Pearson Mean val :: 0.397984 <br />
** RMSE Mean val :: 0.377973 <br />
BCAT1_protein :: Pearson 0.462072 NRMSE 0.472499 RMSE 0.732955 <br />
** Pearson Mean val :: 0.462072 <br />
** RMSE Mean val :: 0.625610 <br />
DDX18_protein :: Pearson 0.473313 NRMSE 0.349328 RMSE 0.110089 <br />
** Pearson Mean val :: 0.473313 <br />
** RMSE Mean val :: 0.265156 <br />
MINA_protein :: Pearson 0.472141 NRMSE 0.240981 RMSE 0.107587 <br />
** Pearson Mean val :: 0.472141 <br />
** RMSE Mean val :: 0.331809 <br />
ETV3_protein :: Pearson 0.346283 NRMSE 0.487088 RMSE 1.062372 <br />
** Pearson Mean val :: 0.346283 <br />
** RMSE Mean val :: 0.654198 <br />
<br />===  KNN & many genes - many targets =====<br />
MYC_protein :: Pearson 0.462724 NRMSE 0.390545 RMSE 0.405426 <br />
MAX_protein :: Pearson 0.320821 NRMSE 0.441483 RMSE 0.606336 <br />
BCAT1_protein :: Pearson 0.295841 NRMSE 0.439726 RMSE 0.824880 <br />
DDX18_protein :: Pearson 0.460793 NRMSE 0.402039 RMSE 0.199117 <br />
MINA_protein :: Pearson 0.478851 NRMSE 0.261247 RMSE 0.090878 <br />
ETV3_protein :: Pearson 0.451368 NRMSE 0.470926 RMSE 0.994252 <br />
** Pearson Mean val :: 0.411733 <br />
** RMSE Mean val :: 0.469075<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
MYC_protein :: Pearson 0.463996 NRMSE 0.485976 RMSE 0.509623 <br />
** Pearson Mean val :: 0.463996 <br />
** RMSE Mean val :: 0.735319 <br />
MAX_protein :: Pearson 0.348930 NRMSE 0.255407 RMSE 0.335498 <br />
** Pearson Mean val :: 0.348930 <br />
** RMSE Mean val :: 0.364281 <br />
BCAT1_protein :: Pearson 0.268126 NRMSE 0.228142 RMSE 0.660724 <br />
** Pearson Mean val :: 0.268126 <br />
** RMSE Mean val :: 0.490506 <br />
DDX18_protein :: Pearson 0.292625 NRMSE 0.235436 RMSE 0.253675 <br />
** Pearson Mean val :: 0.292625 <br />
** RMSE Mean val :: 0.268888 <br />
MINA_protein :: Pearson 0.359047 NRMSE 0.156870 RMSE 0.306617 <br />
** Pearson Mean val :: 0.359047 <br />
** RMSE Mean val :: 0.332157 <br />
ETV3_protein :: Pearson 0.251112 NRMSE 0.342841 RMSE 0.458869 <br />
** Pearson Mean val :: 0.251112 <br />
** RMSE Mean val :: 0.577332 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
MYC_protein :: Pearson 0.470905 NRMSE 0.384348 RMSE 0.346314 <br />
** Pearson Mean val :: 0.470905 <br />
** RMSE Mean val :: 0.587248 <br />
MAX_protein :: Pearson 0.402296 NRMSE 0.551503 RMSE 0.500169 <br />
** Pearson Mean val :: 0.402296 <br />
** RMSE Mean val :: 0.373551 <br />
BCAT1_protein :: Pearson 0.384583 NRMSE 0.469497 RMSE 0.694536 <br />
** Pearson Mean val :: 0.384583 <br />
** RMSE Mean val :: 0.615103 <br />
DDX18_protein :: Pearson 0.473549 NRMSE 0.381145 RMSE 0.162148 <br />
** Pearson Mean val :: 0.473549 <br />
** RMSE Mean val :: 0.288096 <br />
MINA_protein :: Pearson 0.470262 NRMSE 0.225998 RMSE 0.180615 <br />
** Pearson Mean val :: 0.470262 <br />
** RMSE Mean val :: 0.289901 <br />
ETV3_protein :: Pearson 0.142936 NRMSE 0.568472 RMSE 1.008956 <br />
** Pearson Mean val :: 0.142936 <br />
** RMSE Mean val :: 0.662307 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
MYC_protein :: Pearson 0.472045 NRMSE 0.474635 RMSE 0.547570 <br />
MAX_protein :: Pearson 0.297782 NRMSE 0.487957 RMSE 0.600610 <br />
BCAT1_protein :: Pearson 0.192712 NRMSE 0.491630 RMSE 0.794555 <br />
DDX18_protein :: Pearson 0.452363 NRMSE 0.439450 RMSE 0.184158 <br />
MINA_protein :: Pearson 0.469019 NRMSE 0.257627 RMSE 0.101074 <br />
ETV3_protein :: Pearson 0.429098 NRMSE 0.490045 RMSE 0.960668 <br />
** Pearson Mean val :: 0.385503 <br />
** RMSE Mean val :: 0.497000<br />

* test(['COX6C','COX7B','COX7C','COX6B1','COX6A1','COX5A'])
> <br />===  KNN & one gene - one target =====<br />
COX6C_protein :: Pearson 0.264125 NRMSE 0.272108 RMSE 0.552407 <br />
** Pearson Mean val :: 0.264125 <br />
** RMSE Mean val :: 0.539156 <br />
COX7B_protein :: Pearson 0.214808 NRMSE 0.292146 RMSE 1.325097 <br />
** Pearson Mean val :: 0.214808 <br />
** RMSE Mean val :: 1.234621 <br />
COX7C_protein :: Pearson 0.373205 NRMSE 0.286238 RMSE 0.385351 <br />
** Pearson Mean val :: 0.373205 <br />
** RMSE Mean val :: 0.457662 <br />
COX6B1_protein :: Pearson 0.437019 NRMSE 0.302247 RMSE 0.342373 <br />
** Pearson Mean val :: 0.437019 <br />
** RMSE Mean val :: 0.333945 <br />
COX6A1_protein :: Pearson 0.314348 NRMSE 0.251875 RMSE 0.283778 <br />
** Pearson Mean val :: 0.314348 <br />
** RMSE Mean val :: 0.308980 <br />
COX5A_protein :: Pearson 0.358290 NRMSE 0.269213 RMSE 0.312098 <br />
** Pearson Mean val :: 0.358290 <br />
** RMSE Mean val :: 0.305446 <br />
<br />===  KNN & many genes - one target ===== <br />
COX6C_protein :: Pearson 0.267416 NRMSE 0.276352 RMSE 0.680079 <br />
** Pearson Mean val :: 0.267416 <br />
** RMSE Mean val :: 0.543332 <br />
COX7B_protein :: Pearson 0.298864 NRMSE 0.273167 RMSE 1.128993 <br />
** Pearson Mean val :: 0.298864 <br />
** RMSE Mean val :: 1.157278 <br />
COX7C_protein :: Pearson 0.235372 NRMSE 0.302291 RMSE 0.516380 <br />
** Pearson Mean val :: 0.235372 <br />
** RMSE Mean val :: 0.461009 <br />
COX6B1_protein :: Pearson 0.261595 NRMSE 0.274095 RMSE 0.286725 <br />
** Pearson Mean val :: 0.261595 <br />
** RMSE Mean val :: 0.289818 <br />
COX6A1_protein :: Pearson 0.273479 NRMSE 0.242876 RMSE 0.335149 <br />
** Pearson Mean val :: 0.273479 <br />
** RMSE Mean val :: 0.271968 <br />
COX5A_protein :: Pearson 0.285711 NRMSE 0.263843 RMSE 0.311595 <br />
** Pearson Mean val :: 0.285711 <br />
** RMSE Mean val :: 0.249119 <br />
<br />===  KNN & many genes - many targets =====<br />
COX6C_protein :: Pearson 0.355409 NRMSE 0.258573 RMSE 0.596442 <br />
COX7B_protein :: Pearson 0.300368 NRMSE 0.279277 RMSE 1.324336 <br />
COX7C_protein :: Pearson 0.320016 NRMSE 0.308865 RMSE 0.495997 <br />
COX6B1_protein :: Pearson 0.339237 NRMSE 0.291305 RMSE 0.339412 <br />
COX6A1_protein :: Pearson 0.378536 NRMSE 0.269425 RMSE 0.346518 <br />
COX5A_protein :: Pearson 0.352671 NRMSE 0.292258 RMSE 0.344022 <br />
** Pearson Mean val :: 0.341040 <br />
** RMSE Mean val :: 0.507507<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
COX6C_protein :: Pearson 0.370900 NRMSE 0.284908 RMSE 0.600000 <br />
** Pearson Mean val :: 0.370900 <br />
** RMSE Mean val :: 0.565210 <br />
COX7B_protein :: Pearson 0.230022 NRMSE 0.293274 RMSE 1.350194 <br />
** Pearson Mean val :: 0.230022 <br />
** RMSE Mean val :: 1.237281 <br />
COX7C_protein :: Pearson 0.275754 NRMSE 0.284854 RMSE 0.364115 <br />
** Pearson Mean val :: 0.275754 <br />
** RMSE Mean val :: 0.457424 <br />
COX6B1_protein :: Pearson 0.325130 NRMSE 0.298637 RMSE 0.331679 <br />
** Pearson Mean val :: 0.325130 <br />
** RMSE Mean val :: 0.329854 <br />
COX6A1_protein :: Pearson 0.315729 NRMSE 0.265012 RMSE 0.299981 <br />
** Pearson Mean val :: 0.315729 <br />
** RMSE Mean val :: 0.323125 <br />
COX5A_protein :: Pearson 0.321687 NRMSE 0.269914 RMSE 0.313099 <br />
** Pearson Mean val :: 0.321687 <br />
** RMSE Mean val :: 0.305913 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
COX6C_protein :: Pearson 0.320176 NRMSE 0.280544 RMSE 0.660493 <br />
** Pearson Mean val :: 0.320176 <br />
** RMSE Mean val :: 0.548390 <br />
COX7B_protein :: Pearson 0.279833 NRMSE 0.257087 RMSE 1.192762 <br />
** Pearson Mean val :: 0.279833 <br />
** RMSE Mean val :: 1.085017 <br />
COX7C_protein :: Pearson 0.386841 NRMSE 0.292006 RMSE 0.496676 <br />
** Pearson Mean val :: 0.386841 <br />
** RMSE Mean val :: 0.444631 <br />
COX6B1_protein :: Pearson 0.318695 NRMSE 0.273863 RMSE 0.262250 <br />
** Pearson Mean val :: 0.318695 <br />
** RMSE Mean val :: 0.287160 <br />
COX6A1_protein :: Pearson 0.253393 NRMSE 0.252727 RMSE 0.347867 <br />
** Pearson Mean val :: 0.253393 <br />
** RMSE Mean val :: 0.286179 <br />
COX5A_protein :: Pearson 0.301258 NRMSE 0.258070 RMSE 0.320765 <br />
** Pearson Mean val :: 0.301258 <br />
** RMSE Mean val :: 0.244247 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
COX6C_protein :: Pearson 0.288503 NRMSE 0.275175 RMSE 0.690615 <br />
COX7B_protein :: Pearson 0.345789 NRMSE 0.282295 RMSE 1.392076 <br />
COX7C_protein :: Pearson 0.443052 NRMSE 0.296948 RMSE 0.489392 <br />
COX6B1_protein :: Pearson 0.346058 NRMSE 0.290265 RMSE 0.337692 <br />
COX6A1_protein :: Pearson 0.333420 NRMSE 0.261150 RMSE 0.373826 <br />
COX5A_protein :: Pearson 0.371553 NRMSE 0.287176 RMSE 0.343289 <br />
** Pearson Mean val :: 0.354729 <br />
** RMSE Mean val :: 0.509228<br />

* test(['RAD21','STAG1','STAG2','SMC3','SMC1A'])
> <br />===  KNN & one gene - one target =====<br />
RAD21_protein :: Pearson 0.296253 NRMSE 0.282294 RMSE 0.146706 <br />
** Pearson Mean val :: 0.296253 <br />
** RMSE Mean val :: 0.178466 <br />
STAG1_protein :: Pearson 0.324535 NRMSE 0.291637 RMSE 0.209488 <br />
** Pearson Mean val :: 0.324535 <br />
** RMSE Mean val :: 0.254856 <br />
STAG2_protein :: Pearson 0.338543 NRMSE 0.247701 RMSE 0.322492 <br />
** Pearson Mean val :: 0.338543 <br />
** RMSE Mean val :: 0.284711 <br />
SMC3_protein :: Pearson 0.275397 NRMSE 0.253468 RMSE 0.204975 <br />
** Pearson Mean val :: 0.275397 <br />
** RMSE Mean val :: 0.214471 <br />
SMC1A_protein :: Pearson 0.354088 NRMSE 0.272913 RMSE 0.193835 <br />
** Pearson Mean val :: 0.354088 <br />
** RMSE Mean val :: 0.215572 <br />
<br />===  KNN & many genes - one target ===== <br />
RAD21_protein :: Pearson 0.319843 NRMSE 0.236784 RMSE 0.129443 <br />
** Pearson Mean val :: 0.319843 <br />
** RMSE Mean val :: 0.149075 <br />
STAG1_protein :: Pearson 0.312345 NRMSE 0.206737 RMSE 0.142658 <br />
** Pearson Mean val :: 0.312345 <br />
** RMSE Mean val :: 0.188421 <br />
STAG2_protein :: Pearson 0.394263 NRMSE 0.153942 RMSE 0.240700 <br />
** Pearson Mean val :: 0.394263 <br />
** RMSE Mean val :: 0.179054 <br />
SMC3_protein :: Pearson 0.428330 NRMSE 0.131959 RMSE 0.119797 <br />
** Pearson Mean val :: 0.428330 <br />
** RMSE Mean val :: 0.113291 <br />
SMC1A_protein :: Pearson 0.457907 NRMSE 0.109171 RMSE 0.095035 <br />
** Pearson Mean val :: 0.457907 <br />
** RMSE Mean val :: 0.086961 <br />
<br />===  KNN & many genes - many targets =====<br />
RAD21_protein :: Pearson 0.217397 NRMSE 0.290532 RMSE 0.148732 <br />
STAG1_protein :: Pearson 0.303990 NRMSE 0.263935 RMSE 0.197082 <br />
STAG2_protein :: Pearson 0.299325 NRMSE 0.250193 RMSE 0.304093 <br />
SMC3_protein :: Pearson 0.279478 NRMSE 0.245524 RMSE 0.187720 <br />
SMC1A_protein :: Pearson 0.253933 NRMSE 0.265453 RMSE 0.198611 <br />
** Pearson Mean val :: 0.270824 <br />
** RMSE Mean val :: 0.225662<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
RAD21_protein :: Pearson 0.275011 NRMSE 0.276433 RMSE 0.147062 <br />
** Pearson Mean val :: 0.275011 <br />
** RMSE Mean val :: 0.174887 <br />
STAG1_protein :: Pearson 0.314512 NRMSE 0.275178 RMSE 0.198175 <br />
** Pearson Mean val :: 0.314512 <br />
** RMSE Mean val :: 0.241304 <br />
STAG2_protein :: Pearson 0.317952 NRMSE 0.241024 RMSE 0.303276 <br />
** Pearson Mean val :: 0.317952 <br />
** RMSE Mean val :: 0.275644 <br />
SMC3_protein :: Pearson 0.327115 NRMSE 0.264661 RMSE 0.215138 <br />
** Pearson Mean val :: 0.327115 <br />
** RMSE Mean val :: 0.221853 <br />
SMC1A_protein :: Pearson 0.330554 NRMSE 0.260660 RMSE 0.198227 <br />
** Pearson Mean val :: 0.330554 <br />
** RMSE Mean val :: 0.205946 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
RAD21_protein :: Pearson 0.293071 NRMSE 0.250137 RMSE 0.139622 <br />
** Pearson Mean val :: 0.293071 <br />
** RMSE Mean val :: 0.156899 <br />
STAG1_protein :: Pearson 0.290904 NRMSE 0.228472 RMSE 0.146237 <br />
** Pearson Mean val :: 0.290904 <br />
** RMSE Mean val :: 0.208853 <br />
STAG2_protein :: Pearson 0.394540 NRMSE 0.153696 RMSE 0.222017 <br />
** Pearson Mean val :: 0.394540 <br />
** RMSE Mean val :: 0.177627 <br />
SMC3_protein :: Pearson 0.426783 NRMSE 0.133643 RMSE 0.121138 <br />
** Pearson Mean val :: 0.426783 <br />
** RMSE Mean val :: 0.115386 <br />
SMC1A_protein :: Pearson 0.457680 NRMSE 0.109209 RMSE 0.088446 <br />
** Pearson Mean val :: 0.457680 <br />
** RMSE Mean val :: 0.086639 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
RAD21_protein :: Pearson 0.264178 NRMSE 0.282371 RMSE 0.139429 <br />
STAG1_protein :: Pearson 0.367214 NRMSE 0.272274 RMSE 0.211775 <br />
STAG2_protein :: Pearson 0.306964 NRMSE 0.245847 RMSE 0.308610 <br />
SMC3_protein :: Pearson 0.267346 NRMSE 0.238593 RMSE 0.188818 <br />
SMC1A_protein :: Pearson 0.288838 NRMSE 0.256985 RMSE 0.191076 <br />
** Pearson Mean val :: 0.298908 <br />
** RMSE Mean val :: 0.222407<br />

* test(['EXT1','EXT2','OSTF1','KIF2C'])
> <br />===  KNN & one gene - one target =====<br />
EXT1_protein :: Pearson 0.185191 NRMSE 0.352260 RMSE 0.540075 <br />
** Pearson Mean val :: 0.185191 <br />
** RMSE Mean val :: 0.512192 <br />
EXT2_protein :: Pearson 0.302666 NRMSE 0.248014 RMSE 0.509329 <br />
** Pearson Mean val :: 0.302666 <br />
** RMSE Mean val :: 0.397207 <br />
OSTF1_protein :: Pearson 0.285938 NRMSE 0.253082 RMSE 0.317045 <br />
** Pearson Mean val :: 0.285938 <br />
** RMSE Mean val :: 0.242595 <br />
KIF2C_protein :: Pearson 0.384325 NRMSE 0.158142 RMSE 0.437568 <br />
** Pearson Mean val :: 0.384325 <br />
** RMSE Mean val :: 0.325827 <br />
<br />===  KNN & many genes - one target ===== <br />
EXT1_protein :: Pearson 0.310947 NRMSE 0.303708 RMSE 0.261239 <br />
** Pearson Mean val :: 0.310947 <br />
** RMSE Mean val :: 0.326681 <br />
EXT2_protein :: Pearson 0.304302 NRMSE 0.251792 RMSE 0.286750 <br />
** Pearson Mean val :: 0.304302 <br />
** RMSE Mean val :: 0.346679 <br />
OSTF1_protein :: Pearson 0.321796 NRMSE 0.276845 RMSE 0.286548 <br />
** Pearson Mean val :: 0.321796 <br />
** RMSE Mean val :: 0.256051 <br />
KIF2C_protein :: Pearson 0.361475 NRMSE 0.246985 RMSE 0.480475 <br />
** Pearson Mean val :: 0.361475 <br />
** RMSE Mean val :: 0.408223 <br />
<br />===  KNN & many genes - many targets =====<br />
EXT1_protein :: Pearson 0.394567 NRMSE 0.371761 RMSE 0.313015 <br />
EXT2_protein :: Pearson 0.345377 NRMSE 0.282471 RMSE 0.310462 <br />
OSTF1_protein :: Pearson 0.377298 NRMSE 0.274013 RMSE 0.247448 <br />
KIF2C_protein :: Pearson 0.344495 NRMSE 0.253235 RMSE 0.472460 <br />
** Pearson Mean val :: 0.365434 <br />
** RMSE Mean val :: 0.366864<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
EXT1_protein :: Pearson 0.186217 NRMSE 0.356769 RMSE 0.598101 <br />
** Pearson Mean val :: 0.186217 <br />
** RMSE Mean val :: 0.526714 <br />
EXT2_protein :: Pearson 0.273433 NRMSE 0.249155 RMSE 0.460522 <br />
** Pearson Mean val :: 0.273433 <br />
** RMSE Mean val :: 0.395403 <br />
OSTF1_protein :: Pearson 0.284162 NRMSE 0.254657 RMSE 0.312166 <br />
** Pearson Mean val :: 0.284162 <br />
** RMSE Mean val :: 0.244062 <br />
KIF2C_protein :: Pearson 0.377718 NRMSE 0.162715 RMSE 0.429968 <br />
** Pearson Mean val :: 0.377718 <br />
** RMSE Mean val :: 0.334244 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
EXT1_protein :: Pearson 0.290541 NRMSE 0.296332 RMSE 0.248972 <br />
** Pearson Mean val :: 0.290541 <br />
** RMSE Mean val :: 0.322250 <br />
EXT2_protein :: Pearson 0.296698 NRMSE 0.261196 RMSE 0.289290 <br />
** Pearson Mean val :: 0.296698 <br />
** RMSE Mean val :: 0.359055 <br />
OSTF1_protein :: Pearson 0.223895 NRMSE 0.279269 RMSE 0.272630 <br />
** Pearson Mean val :: 0.223895 <br />
** RMSE Mean val :: 0.258246 <br />
KIF2C_protein :: Pearson 0.364444 NRMSE 0.231101 RMSE 0.416099 <br />
** Pearson Mean val :: 0.364444 <br />
** RMSE Mean val :: 0.383662 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
EXT1_protein :: Pearson 0.377053 NRMSE 0.390915 RMSE 0.360496 <br />
EXT2_protein :: Pearson 0.340162 NRMSE 0.274592 RMSE 0.267626 <br />
OSTF1_protein :: Pearson 0.335355 NRMSE 0.284017 RMSE 0.276613 <br />
KIF2C_protein :: Pearson 0.325560 NRMSE 0.267664 RMSE 0.492261 <br />
** Pearson Mean val :: 0.344532 <br />
** RMSE Mean val :: 0.371381<br />

* test(['CCND1','CDK4','RB1','TFDP1','CDK6'])
> <br />===  KNN & one gene - one target =====<br />
CCND1_protein :: Pearson 0.379743 NRMSE 0.165054 RMSE 0.423001 <br />
** Pearson Mean val :: 0.379743 <br />
** RMSE Mean val :: 0.410084 <br />
CDK4_protein :: Pearson 0.249091 NRMSE 0.269337 RMSE 0.341943 <br />
** Pearson Mean val :: 0.249091 <br />
** RMSE Mean val :: 0.290628 <br />
RB1_protein :: Pearson 0.304406 NRMSE 0.223619 RMSE 0.231700 <br />
** Pearson Mean val :: 0.304406 <br />
** RMSE Mean val :: 0.282985 <br />
TFDP1_protein :: Pearson 0.286860 NRMSE 0.240687 RMSE 0.237252 <br />
** Pearson Mean val :: 0.286860 <br />
** RMSE Mean val :: 0.245307 <br />
CDK6_protein :: Pearson 0.369648 NRMSE 0.205926 RMSE 0.440995 <br />
** Pearson Mean val :: 0.369648 <br />
** RMSE Mean val :: 0.332832 <br />
<br />===  KNN & many genes - one target ===== <br />
CCND1_protein :: Pearson 0.369319 NRMSE 0.170843 RMSE 0.435140 <br />
** Pearson Mean val :: 0.369319 <br />
** RMSE Mean val :: 0.428173 <br />
CDK4_protein :: Pearson 0.273350 NRMSE 0.281076 RMSE 0.343586 <br />
** Pearson Mean val :: 0.273350 <br />
** RMSE Mean val :: 0.267761 <br />
RB1_protein :: Pearson 0.271126 NRMSE 0.206392 RMSE 0.340324 <br />
** Pearson Mean val :: 0.271126 <br />
** RMSE Mean val :: 0.301081 <br />
TFDP1_protein :: Pearson 0.261254 NRMSE 0.227529 RMSE 0.260989 <br />
** Pearson Mean val :: 0.261254 <br />
** RMSE Mean val :: 0.250426 <br />
CDK6_protein :: Pearson 0.348343 NRMSE 0.209845 RMSE 0.489777 <br />
** Pearson Mean val :: 0.348343 <br />
** RMSE Mean val :: 0.346856 <br />
<br />===  KNN & many genes - many targets =====<br />
CCND1_protein :: Pearson 0.332588 NRMSE 0.189994 RMSE 0.490259 <br />
CDK4_protein :: Pearson 0.325695 NRMSE 0.293442 RMSE 0.368136 <br />
RB1_protein :: Pearson 0.276836 NRMSE 0.224444 RMSE 0.367897 <br />
TFDP1_protein :: Pearson 0.156774 NRMSE 0.248075 RMSE 0.265354 <br />
CDK6_protein :: Pearson 0.335688 NRMSE 0.214541 RMSE 0.484685 <br />
** Pearson Mean val :: 0.285516 <br />
** RMSE Mean val :: 0.341260<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
CCND1_protein :: Pearson 0.371279 NRMSE 0.166889 RMSE 0.449759 <br />
** Pearson Mean val :: 0.371279 <br />
** RMSE Mean val :: 0.418286 <br />
CDK4_protein :: Pearson 0.277874 NRMSE 0.280519 RMSE 0.365068 <br />
** Pearson Mean val :: 0.277874 <br />
** RMSE Mean val :: 0.303393 <br />
RB1_protein :: Pearson 0.321365 NRMSE 0.219334 RMSE 0.244913 <br />
** Pearson Mean val :: 0.321365 <br />
** RMSE Mean val :: 0.279835 <br />
TFDP1_protein :: Pearson 0.309556 NRMSE 0.233562 RMSE 0.239104 <br />
** Pearson Mean val :: 0.309556 <br />
** RMSE Mean val :: 0.239421 <br />
CDK6_protein :: Pearson 0.364260 NRMSE 0.206289 RMSE 0.444783 <br />
** Pearson Mean val :: 0.364260 <br />
** RMSE Mean val :: 0.332755 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
CCND1_protein :: Pearson 0.373047 NRMSE 0.168467 RMSE 0.458430 <br />
** Pearson Mean val :: 0.373047 <br />
** RMSE Mean val :: 0.422008 <br />
CDK4_protein :: Pearson 0.255330 NRMSE 0.276311 RMSE 0.367100 <br />
** Pearson Mean val :: 0.255330 <br />
** RMSE Mean val :: 0.267318 <br />
RB1_protein :: Pearson 0.284334 NRMSE 0.208605 RMSE 0.336076 <br />
** Pearson Mean val :: 0.284334 <br />
** RMSE Mean val :: 0.305048 <br />
TFDP1_protein :: Pearson 0.268106 NRMSE 0.220368 RMSE 0.264446 <br />
** Pearson Mean val :: 0.268106 <br />
** RMSE Mean val :: 0.244189 <br />
CDK6_protein :: Pearson 0.350760 NRMSE 0.208160 RMSE 0.495206 <br />
** Pearson Mean val :: 0.350760 <br />
** RMSE Mean val :: 0.346313 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
CCND1_protein :: Pearson 0.341143 NRMSE 0.184965 RMSE 0.499305 <br />
CDK4_protein :: Pearson 0.288639 NRMSE 0.285398 RMSE 0.371282 <br />
RB1_protein :: Pearson 0.274473 NRMSE 0.211572 RMSE 0.369724 <br />
TFDP1_protein :: Pearson 0.170729 NRMSE 0.241973 RMSE 0.265241 <br />
CDK6_protein :: Pearson 0.330014 NRMSE 0.214995 RMSE 0.469987 <br />
** Pearson Mean val :: 0.281000 <br />
** RMSE Mean val :: 0.333726<br />

* test(['NDRG1','ANXA5','CNDP2','MAOA','NDRG3','NDRG4'])
> <br />===  KNN & one gene - one target =====<br />
NDRG1_protein :: Pearson 0.351696 NRMSE 0.225902 RMSE 0.452997 <br />
** Pearson Mean val :: 0.351696 <br />
** RMSE Mean val :: 0.396118 <br />
ANXA5_protein :: Pearson 0.286694 NRMSE 0.218804 RMSE 0.330431 <br />
** Pearson Mean val :: 0.286694 <br />
** RMSE Mean val :: 0.307361 <br />
CNDP2_protein :: Pearson 0.266703 NRMSE 0.269041 RMSE 0.278636 <br />
** Pearson Mean val :: 0.266703 <br />
** RMSE Mean val :: 0.265447 <br />
MAOA_protein :: Pearson 0.287548 NRMSE 0.249374 RMSE 0.772331 <br />
** Pearson Mean val :: 0.287548 <br />
** RMSE Mean val :: 0.806540 <br />
NDRG3_protein :: Pearson 0.307174 NRMSE 0.222926 RMSE 0.236196 <br />
** Pearson Mean val :: 0.307174 <br />
** RMSE Mean val :: 0.245630 <br />
NDRG4_protein :: Pearson 0.362435 NRMSE 0.450856 RMSE 1.163401 <br />
** Pearson Mean val :: 0.362435 <br />
** RMSE Mean val :: 1.030742 <br />
<br />===  KNN & many genes - one target ===== <br />
NDRG1_protein :: Pearson 0.441360 NRMSE 0.365557 RMSE 0.695617 <br />
** Pearson Mean val :: 0.441360 <br />
** RMSE Mean val :: 0.526002 <br />
ANXA5_protein :: Pearson 0.420553 NRMSE 0.348006 RMSE 0.259524 <br />
** Pearson Mean val :: 0.420553 <br />
** RMSE Mean val :: 0.303646 <br />
CNDP2_protein :: Pearson 0.420168 NRMSE 0.303242 RMSE 0.230741 <br />
** Pearson Mean val :: 0.420168 <br />
** RMSE Mean val :: 0.244984 <br />
MAOA_protein :: Pearson 0.361334 NRMSE 0.396224 RMSE 1.063862 <br />
** Pearson Mean val :: 0.361334 <br />
** RMSE Mean val :: 0.870930 <br />
NDRG3_protein :: Pearson 0.434007 NRMSE 0.314887 RMSE 0.217270 <br />
** Pearson Mean val :: 0.434007 <br />
** RMSE Mean val :: 0.222966 <br />
NDRG4_protein :: Pearson 0.422630 NRMSE 0.381237 RMSE 1.138984 <br />
** Pearson Mean val :: 0.422630 <br />
** RMSE Mean val :: 0.915848 <br />
<br />===  KNN & many genes - many targets =====<br />
NDRG1_protein :: Pearson 0.408089 NRMSE 0.359519 RMSE 0.516778 <br />
ANXA5_protein :: Pearson 0.305194 NRMSE 0.381588 RMSE 0.293434 <br />
CNDP2_protein :: Pearson 0.406352 NRMSE 0.318115 RMSE 0.230583 <br />
MAOA_protein :: Pearson 0.449883 NRMSE 0.439074 RMSE 1.123967 <br />
NDRG3_protein :: Pearson 0.224581 NRMSE 0.434485 RMSE 0.321840 <br />
NDRG4_protein :: Pearson 0.380616 NRMSE 0.447943 RMSE 1.165818 <br />
** Pearson Mean val :: 0.362452 <br />
** RMSE Mean val :: 0.574761<br />
<br />===  RAND FOREST & one gene - one target ===== <br />
NDRG1_protein :: Pearson 0.359187 NRMSE 0.224586 RMSE 0.453581 <br />
** Pearson Mean val :: 0.359187 <br />
** RMSE Mean val :: 0.393551 <br />
ANXA5_protein :: Pearson 0.270983 NRMSE 0.226524 RMSE 0.327794 <br />
** Pearson Mean val :: 0.270983 <br />
** RMSE Mean val :: 0.313671 <br />
CNDP2_protein :: Pearson 0.267072 NRMSE 0.262434 RMSE 0.285232 <br />
** Pearson Mean val :: 0.267072 <br />
** RMSE Mean val :: 0.259798 <br />
MAOA_protein :: Pearson 0.278168 NRMSE 0.261690 RMSE 0.870881 <br />
** Pearson Mean val :: 0.278168 <br />
** RMSE Mean val :: 0.845874 <br />
NDRG3_protein :: Pearson 0.317471 NRMSE 0.204043 RMSE 0.209332 <br />
** Pearson Mean val :: 0.317471 <br />
** RMSE Mean val :: 0.226831 <br />
NDRG4_protein :: Pearson 0.407042 NRMSE 0.423150 RMSE 1.036012 <br />
** Pearson Mean val :: 0.407042 <br />
** RMSE Mean val :: 1.022607 <br />
<br />===  RAND FOREST & many genes - one target ===== <br />
NDRG1_protein :: Pearson 0.434345 NRMSE 0.376199 RMSE 0.682937 <br />
** Pearson Mean val :: 0.434345 <br />
** RMSE Mean val :: 0.547726 <br />
ANXA5_protein :: Pearson 0.251706 NRMSE 0.356930 RMSE 0.278130 <br />
** Pearson Mean val :: 0.251706 <br />
** RMSE Mean val :: 0.311546 <br />
CNDP2_protein :: Pearson 0.397386 NRMSE 0.311121 RMSE 0.247302 <br />
** Pearson Mean val :: 0.397386 <br />
** RMSE Mean val :: 0.249746 <br />
MAOA_protein :: Pearson 0.413552 NRMSE 0.377911 RMSE 1.031523 <br />
** Pearson Mean val :: 0.413552 <br />
** RMSE Mean val :: 0.852161 <br />
NDRG3_protein :: Pearson 0.433609 NRMSE 0.293446 RMSE 0.233489 <br />
** Pearson Mean val :: 0.433609 <br />
** RMSE Mean val :: 0.212849 <br />
NDRG4_protein :: Pearson 0.430115 NRMSE 0.341678 RMSE 1.025056 <br />
** Pearson Mean val :: 0.430115 <br />
** RMSE Mean val :: 0.839637 <br />
<br />===  RAND FOREST & many genes - many targets ===== <br />
NDRG1_protein :: Pearson 0.448797 NRMSE 0.379395 RMSE 0.647689 <br />
ANXA5_protein :: Pearson 0.282549 NRMSE 0.394137 RMSE 0.330387 <br />
CNDP2_protein :: Pearson 0.398926 NRMSE 0.322207 RMSE 0.242059 <br />
MAOA_protein :: Pearson 0.307692 NRMSE 0.469025 RMSE 1.208399 <br />
NDRG3_protein :: Pearson 0.404999 NRMSE 0.408686 RMSE 0.264388 <br />
NDRG4_protein :: Pearson 0.296129 NRMSE 0.422598 RMSE 1.148884 <br />
** Pearson Mean val :: 0.356515 <br />
** RMSE Mean val :: 0.581800<br />

