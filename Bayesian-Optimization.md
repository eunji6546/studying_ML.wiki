# Pre Works 
http://sanghyukchun.github.io/99/#conclusion
을 보고 공부. 수식을 다 이해하긴 어렵지만, 일단 grid 로 optimal 한 hyper parameters를 찾는 것 보다, initial 한 random 에서 부터, 현재까지 관측한 데이터들을 바탕으로 다음에는 어떤 지점을 관측해서 블랙박스인 target function의 maximum을 찾아내는 방법이다. 

https://github.com/fmfn/BayesianOptimization
스타를 드리옵고 설치, 두 가지 노트북을 보고 대충 어떻게 쓰는지 파악해본다. 

이제 서바이벌 코드에 적용해보기!

첫번째 막힘 : score를 리턴하는 Custom Objective function 을 정의해서 BayesianOptimization 에 넣어 줘야 하는데, 여기에 y_pred로 들어가는 값이 Dense 자체인 것 같다. ..
-> 일단 c index가 아닌 regression 자체의 mse를 기준으로 bayesian optimization 돌렸다. 크게 하이퍼 파라미터의 범위를 정하고, 어느 간격으로 탐색할건지 정해주고, 이터레이션 만큼 확인 해보는 방식인 것 같은데, 파라미터들이 많다 보니 거기서 엉킨게, 에러 메세지에도 충분한 정보가 없어 엄청 헤메었다. 원인은 함수에 직접적으로 넣어야 하는 아규먼트가 아닌 cancer type, feature type이 문제였다 흑 ㅠㅠ 

# Basic BO 
https://github.com/eunji6546/studying_ML/blob/master/Survival/BayesianOptimization%20/train_bayesian.py

## TODO 
1. multi modal python files 
    1-1. just concat --- maybe 150 samples 
    1-2. RN pairs 
2. PCA, AutoEncoder 적용 
    2-1. only PCA
    2-2. only AE
    2-3. Both 
3. Bayesian 의 params 도 조절,, 시간도 재어보기 

4. Objective function C-index로 써보기 