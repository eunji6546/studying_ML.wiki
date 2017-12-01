## 1. Intro

기존의 딥러닝 기술은 grid-like structure 라 Network Biology ( Any network that applies to biology ), network data를 다루지 못한다. 최근 그래프 기반의 딥러닝 기술이 등장했다. 이에 CNN 과 RN을 hybrid 한 novel한 모델을 제안한다. 
-> biological graph를 1)graph based CNN을 통해 capture localized patterns of associating gene하고 2) RN을 통해 1)에서 찾았던 패턴들 끼리의 relation 을 학습한다. 

## 2. Related Work 

### 2-1. DeepLearnings on Graph 
그래프 기반 딥러닝 기술들을 리뷰한 부분 

* RNN(recurrent neural network) : 

    GNN(graph NN)- extension of recursive neural network and random walk로 'stable equilibrium'(@@) 에 이를 때까지 propagate한 후 그 그룹을 classification 이나 regression 예측의 feature로 쓴다. 

    GGS-NN(gated graph sequence NN) - GNN의 확장. gated recurrent unit(@@)을 introduce하고 output sequence를 수정하였다..

* CNN 

    CNN을 그래프 버전으로 바꾼 연구가 있었으나 large-scale classification problem에 쓰기에는 O(n^2)의 매트릴스 계산 때문에 스케일업이 힘들었음

    SCNN(spectral graph CNN) - 이 논문의 approach 의 KEY COMPONENT. Chevyshev approximation technique로 efficiency를 향상시킴. 


### 2-2. Relation reasoning 

    Deepmind의 최근 RN사용 

## 3. Methods 
### 3-1. 
    

  
    

