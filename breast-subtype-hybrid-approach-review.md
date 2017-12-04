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
### 3-1. Localized pattern representation by graph CNN

sample p 에서의 graph signal(발현량)을 xp ∈ R^n 로 둔다. 
Laplacian matrix L을 가지고 xp의 spectral localized pattern을 찾는데, 
graph structure G(바이오 네트워크일듯.? @@)를 중심으로 L = D - A 로 얻을 수 있다. 여기서 D는 G의 weighted degree matrix이고, A 는 adjacency matrix이다. 
이 graph Laplacian 'graph shift operator'(@@)라서 diverse patterns in graph signal processing을 찾을 수 있다.
 
기본적으로 L과 그래프 시그널 x를 곱해 각 노드와 그 이웃들간의 signal 차이를 얻을 수 있다. 

In addition, "graph convolution of signal x" 도 graph Laplacian으로 정의할 수 있다. 
L을 eigenvalue decomposition하면 L = U ΛU^T  (https://www.utdallas.edu/~herve/Abdi-EVD2007-pretty.pdf 참조 - U는 노말라이즈된 아이젠 벡터의 매트릭스이고 Λ는 diagonal이 아이겐밸류인 매트릭스)이고 
아래의 논문에 따르면 L은 모든 아이젠 밸류 >=0 인 symmetric positive semidefinite matrix 이기 때문에 아이젠 벡터 {ul}nl=1 는 a complete set of orthonormal eigenvectors이고, graph Fourier transform is defined as xˆ = U T x and inverse graph Fourier transform is defined as x = Uxˆ
(https://arxiv.org/pdf/1606.09375.pdf - 를 완전히 읽어야 수식이나 의미를 이해할 수 있을 듯. )
(수식1) 두 개의 인풋 시그널의 convolution 을 define하는 equation 으로 F와 F-1은 Fourier, inverse Fourier transform이다. 
수식 1 을 푸리에 변환을 적용하면 
(수식2) the element-wise Hadamard product and y(Λ) ∈R^n is a diagonal matrix diag([yhat(λ1), ..., yhat(λn)]).
U는 인풋 그래프의 topology 에 의해 결정되기 때문에 only the matrix y(Λ) 만이 다양한 형태의 convolution filter를 결정하고, learnable parameters in graph convolution 으로 사용될 수 있다. graph convolution filter들 중 proposed method 는 polynomial parametrized filter는 (참조1)으로 K-hop neighboring nodes 의 localized signal patterns를 표현할 수 있도록 했다. 여기서 computational complexity가 O(n^2)를 Chebyshev expansion 으로 (참조2) (참조3) 으로 줄일 수 있다. 
다시 수식 2에 이를 적용하면 (수식3)이고 전체 filtering operation 이 O(K|E|)밖에 요구되지 않으며 fully differentiable이라 backpropagation algorithm 으로 러닝할 수 있다. 
또 이렇게 만들어진 Convolutional graph signal 을 pooling 한다.(by Graclus algorithm - Dhillon, Guan, and Kulis 2007). 몇가지 pooling strategies 중 average pooling 하였다. 

=> 뒤로 가서 잘 이해 안됨.. 한 샘플 샘플 차차 cov하고, 그 mean값 풀링이 민값 이하는 잘라내는건가?? @@ 
=> 요약 : L이라는 그래프로 

### 3-2. Learning relation between graph entities using relation network

기존의 RN은 (수식4) 인풋이 오브젝트의 set으로 function f와 g로 구성된 MLP (참조4) 과 LSTM으로 만들어진 쿼리로 (참조5)

이 task에서 기존의 RN architecture를 쓰면, embedding query q도 없기 때문에 

    1) problem 에 관련없는 object pair는 학습을 방해하고
    2) object가 너무 많기 때문에 모든 pair를 고려하는 것은 not feasible 
    하다는 두 가지 문제점이 있다.

따라서 

    1) edge weight를 내림차순 정렬하고 상위 k개의 엣지만 object pair로 사용하였다. 
    2) 그리고 그 엣지의 두 오브젝트 간의 relation은 g라는 함수로 inferred되었다. 
    3) 기존의 MLP의 f, g function과 다른 function 을 썼는데, g는 separated parameters for each of object pairs이고 f는 linear ensemble summation. 
 
   
=> (수식 5) where εi,j is a learnable parameter that can be interpreted as an attention of each object pairs for the task, oi ∈ R is object embedding for each of graph nodes, and m is the number of convolution filter in the last graph convolution layer.


### 3-3. Merging graph convolution layer and relation network

* Final output 
(수식6) 

* h(xi) is a composition of functions: graph convolution, pooling, and fully connected layer.
    1) input signal xi is normalized by batch normalization method 
    2) 1)을 거친 input signal is filtered by a graph convolution layer as defined in eq3. 
    3) process를 accelerate 하고 learning parameter를 regularize하기 위해 convoluted signal을 batch normalization method 를 통해 노말라이즈 한다. 
    4) RELU activation을 적용한다. 
    5) Average pooling을 적용한다. 

    2-5의 과정을 graph convolution layer라고 한다. 
    graph convolution layer를 두 번 거친 후 final feature map 이 fully connected layer의 input이 되고, 이것의 output이 h의 output이다. 
    (참조6)

* Relation Network 
    last graph convolution layer의 output is represented as feature maps that were directly input to the relation network. 
    수식6 에서의 아웃풋과 classification label간의 cross-entropy 가 final objective function으로 쓰인다. 
    ( 파라미터 초기화에 Xavier initialization technique (Glorot and Bengio 2010),
    parameter optimization에 Adam (Kingma and Ba 2014) optimization, 
    그리고 트레이닝은 mini batch training 을 사용한다) 

* Hyper parameters 

    - Graph convolution layer : 각각 32개의 convolution filters. 첫번째 layer 의 K = 10, 두번째 레이어는 2. Pooling size 는 둘다 2. 

    - Two fully connected layer : 각각 1024, 512 hidden nodes 로 구성. 

    - Relation Network : top 1000개의 edge 선택. MLP의 g function은 128, 128 hidden nodes로 구성된 2 개의 layer로 이루어져 있다. 

    - mini batch size = 100, learning_rate = 1e-3, L2 regularization coefficient = 5e-4

## Results and Dataset 
