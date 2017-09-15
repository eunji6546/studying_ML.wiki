## Objective 

환자별로 clustering 하여, dream challenge sub challenge2 에서 Gene별로 RN 모델을 만들 때에 cna, rna, cna*rna 외에 추가로 feature로 넣을 의미가 있는지 알아본다. 

## Data 

clustering을 환자 별 

- cna only(77 rows × 16885 columns)
- rna only(77 rows × 16885 columns)
- cna+rna(77 rows × 32000 columns) 

로 구성

ex)               A1BG.      A2M.       A2ML1.    .... 

TCGA-A2-A0CM -1.381720.  -0.61473.    7.555057	

TCGA-A2-A0D2	

TCGA-A2-A0EQ	


Nan 을 0 으로 채웠다. 

## K-means clustering 

k 개의 클러스터로 나뉨을 정해주면, 랜덤 혹은 init으로 넣어 준 방식으로 초기 중심 값을 정하고, 그에 가까이 있는 점들을 cluster로 가정하고, 

그 클러스터들의 평균과 중심 값이 다르면 평균 값을 기준으로 클러스터링 하는 과정을 통해 클러스터링 하는 방법. 



환자 수가 적어 2가지 클러스터로만 나누기로 했다. 

     num_clusters = 2
     km = KMeans(n_clusters = num_clusters, init='k-means++')

[KMeans Document](http://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html) 




먼저 can 기준으로 클러스터링 해보았다. 

여러번 돌려보니 환자 A0CM과 A0T3이 대체로 각각 다른 클러스터에 들어있었고 이들을 기준으로 

클러스터링을 5번 반복했을 때 비슷한 환자들끼리 클러스터링 되는지 확인해보았다. 


또 이 위의 작업을 5번 반복한 결과 

> result of cm is 32 result of t3 is 13 

> result of cm is 52 result of t3 is 12 

> result of cm is 47 result of t3 is 12 

> result of cm is 53 result of t3 is 8 

> result of cm is 49 result of t3 is 11 


위 다섯 가지의 overlap 을 또 구해보면 

> ['TCGA-A2-A0EV', 'TCGA-A2-A0T6', 'TCGA-A2-A0YC', 'TCGA-A2-A0YD', 'TCGA-A2-A0YF', 'TCGA-A7-A0CE', 'TCGA-A7-A13F', 'TCGA-A8-A08Z', 'TCGA-A8-A09G', 'TCGA-AN-A0AM', 'TCGA-AN-A0FK', 'TCGA-AO-A0J9', 'TCGA-AO-A0JC', 'TCGA-AO-A0JJ', 'TCGA-AR-A0TR', 'TCGA-AR-A0TT', 'TCGA-AR-A1AS', 'TCGA-AR-A1AV', 'TCGA-BH-A0BV', 'TCGA-BH-A0C1', 'TCGA-BH-A0C7', 'TCGA-BH-A0DG', 'TCGA-BH-A0E1', 'TCGA-BH-A0E9', 'TCGA-C8-A12V', 'TCGA-E2-A154']

> 26

>['TCGA-A2-A0T3', 'TCGA-A7-A0CJ', 'TCGA-A8-A06N', 'TCGA-A8-A079', 'TCGA-AN-A0AJ', 'TCGA-AO-A03O', 'TCGA-E2-A15A']

> 7

어느정도 의미있어보이나 

주어진 patient_features.csv 와 비교하면 확연한 상관관계는 찾을 수 없음... 

K Means 로 labeling 한 값들과 .csv 파일 안의 카테고리들을 넣고 .corr을 돌려봐도 극히 낮은 값이 나온당.. 

* 이걸 일단 넣고 돌려본다면..? 


* cna only, rna only, cna+rna 로 clustering 하고 
(일단 다섯번 반복하고 의미있는지 살펴보는건 안함) -> 해봤는데 엄청 균일하게 나옴. 

.corr 해보니 rna-pam50 와 rna only 일때 0.766642, cna+rna 일때 -0.819373 





## Further 

http://scikit-learn.org/stable/modules/clustering.html

