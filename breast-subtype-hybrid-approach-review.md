## 1. Intro

기존의 딥러닝 기술은 grid-like structure 라 Network Biology( Any network that applies to biology ) data를 다루지 못한다.

최근 그래프 기반의 딥러닝 기술이 등장했다. 이에 CNN 과 RN을 hybrid 한 novel한 모델을 제안한다. 

-> biological graph를 

1) graph based CNN을 통해 capture localized patterns of associating gene하고 

2) RN을 통해 1.에서 찾았던 패턴들 끼리의 relation 을 학습한다. 

## 2. Related Work 

### 2-1. DeepLearnings on Graph 
그래프 기반 딥러닝 기술들을 리뷰한 부분 

* RNN(recurrent neural network) : 

    GNN(graph NN)- extension of recursive neural network and random walk로 'stable equilibrium'(@@) 에 이를 때까지 propagate한 후 그 그룹을 classification 이나 regression 예측의 feature로 쓴다. 

    GGS-NN(gated graph sequence NN) - GNN의 확장. gated recurrent unit(@@)을 introduce하고 output sequence를 수정하였다..

* CNN 

    CNN을 그래프 버전으로 바꾼 선행 연구가 있었으나 O(n^2)의 매트릭스 연산으로 스케일업이 힘들어 large-scale classification problem에 적용이 힘듦

    **SCNN(spectral graph CNN)** - 이 논문의 approach 의 KEY COMPONENT. Chevyshev approximation technique로 efficiency를 향상시킴. 


      Spectral Graph Theory 

      the study of the properties of a graph in relationship to the characteristic polynomial, eigenvalues, 
      and eigenvectors of matrices associated with the graph, such as its adjacency matrix or Laplacian matrix.



### 2-2. Relation reasoning 

Deepmind의 최근 RN을 modify 

## 3. Methods 
![Fig2](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/그림2.png)

1. (Fig2-A) graph convolution step to represent and capture the localized patterns of the graph nodes(genes) 
2. (Fig2-B) 1로부터 얻은 gene sets 들 간의 complex association 을 학습하는 모델을 만듦 
3. graph convolution layer의 representation과 RN layer를 merge

![Denotes](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/참조8.jpeg)

### 3-1. Localized pattern representation by graph CNN

Laplacian matrix L을 가지고 xp의 spectral localized pattern을 찾는데, 이것은 기존의 signal convolution theorem 을 spectral graph 영역의 convolution으로 확장하는 과정을 통해 가능해진다. 


* **Laplacian matrix L** :  a matrix representation of a graph. The Laplacian matrix can be used to find many useful properties of a graph.
    - L = D - A 
    - graph structure G(ex, bio network)
    - D = G의 weighted degree matrix
    - A = G의 weighted adjacency matrix

    ![Laplacian Example](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/참조7.png) 


    - 이 graph Laplacian L은 'graph shift operator' 처럼 쓰일 수 있어서 can represent diverse patterns of the graph in graph signal processing을 찾을 수 있다.
 
    - 기본적으로 L과 그래프 시그널 x(발현량)를 곱해 각 노드와 그 이웃들간의 signal 차이를 얻을 수 있다. 

* **Graph Convolution of Signal x.** 

    In addition, "graph convolution of signal x" 도 graph Laplacian을 가지고 정의될 수 있다.
 
    - Step 1 : L을 eigenvalue decomposition하면 L = U ΛU^T(1) 이고, L은 모든 아이젠 밸류가 >=0 으로 symmetric positive semidefinite matrix 이기 때문에 아이젠 벡터 ![](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/참조9.png) 는 a complete set of orthonormal eigenvectors이고(2), graph Fourier transform is defined as ![](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/참조10.png) and inverse graph Fourier transform is defined as ![](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/참조11.png)


        ( 1: https://www.utdallas.edu/~herve/Abdi-EVD2007-pretty.pdf 참조 - U는 노말라이즈된 아이젠 벡터의 매트릭스이고 Λ는 diagonal이 아이겐밸류인 매트릭스) 

        ( 2: https://math.stackexchange.com/questions/82467/eigenvectors-of-real-symmetric-matrices-are-orthogonal)
        ( 3: https://arxiv.org/pdf/1606.09375.pdf - 를 완전히 읽어야 수식이나 의미를 이해할 수 있을 듯. )

    - Step2 : Convolution theorem from signal processing domain to graph convolution 
         ![수식1](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/수식1.png)

         
         두 개의 인풋 시그널의 convolution 을 define하는 equation 으로 F와 F-1은 Fourier, inverse Fourier transform이다. 

         Graph Spectral domain에서 푸리에 변환은 정의되어있기 때문에 이렇게 그래프 컨벌루전을 유도할 수 있다. 
         ![수식2](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/수식2.png)

         - 동그라미는 the element-wise Hadamard product 
         - y(Λ) ∈R^n is a diagonal matrix diag([yhat(λ1), ..., yhat(λn)]). 
         - U는 인풋 그래프의 topology 에 의해 결정되기 때문에 only the matrix **y(Λ)** 만이 다양한 형태의 convolution filter를 결정하고, learnable parameters in graph convolution 으로 사용될 수 있다. graph convolution filter들 중 polynomial parametrized filter ![참조1](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/참조1.png) 가 이 논문에서 proposed method 였다. 이 filter는 K-hop neighboring nodes 의 localized signal patterns를 표현할 수 있도록 했다.    
         - 여기서 computational complexity는 O(n^2)이다. 
         - Chebyshev expansion : ![참조2](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/참조2.png) ![참조3](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/참조3.png) 으로 줄일 수 있다.

         
         - 좀 더 보기 쉬운 표기 ! (https://arxiv.org/pdf/1606.09375.pdf)
          ![수식2-2](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/수식2-2.png) <br/>
          두 시그널(gene expression 에 대한 vector)을 x,y라고 하면 graph convolution filter가 g-thetha 인 것.  
          이 g-thetha를 polynomial parametrization 하면
          ![수식2-3](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/수식2-3.png) <br/>
          이 식도 U based multiplication때문에 O(n^2)이 소요되고, 이를 해결하기 위해 recursive formula - Chebyshev expansion d을 사용하면 
          ![수식2-4](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/수식2-4.png) <br/>

전체 filtering operation 이 O(K|E|)밖에 요구되지 않으며 fully differentiable이라 backpropagation algorithm 으로 러닝할 수 있다. 
    - Step 3 : Convolutional graph signal 을 pooling 한다.(by Graclus algorithm - Dhillon, Guan, and Kulis 2007). pooling strategy는 average pooling이 가장 잘 나왔다.

![CNN-pooling-ex](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/ahffk1.png) 


### 3-2. Learning relation between graph entities using relation network

- 기존의 RN : 인풋이 오브젝트의 set과 LSTM으로 만들어진 쿼리로 function f와 g로 구성된 MLP 

![참조5](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/참조5.png)

이 task에서 기존의 RN architecture를 쓰면, embedding query q도 없기 때문에 

    1) problem 에 관련없는 object pair는 학습을 방해하고
    2) object가 너무 많기 때문에 모든 pair를 고려하는 것은 not feasible 
    하다는 두 가지 문제점이 있다.

따라서 

    1) edge weight를 내림차순 정렬하고 상위 k개의 엣지만 object pair로 사용하였다. 
    2) 그리고 그 엣지의 두 오브젝트 간의 relation은 g라는 함수로 inferred되었다. 
    3) 기존의 MLP의 f, g function과 다른 function 을 썼는데, g는 MLP with separated parameters for each of object pairs이고 f는 linear ensemble summation. 
 
   
=> ![수식5](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/수식5.png) 
where εi,j is a learnable parameter that can be interpreted as an attention of each object pairs for the task, oi ∈ R^m is object embedding for each of graph nodes, and m is the number of convolution filter in the last graph convolution layer.


### 3-3. Merging graph convolution layer and relation network

* **Final output **

![수식6](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/수식6.png)

* **h(xi)** is a composition of functions: graph convolution, pooling, and fully connected layer.

    

    (그림2)![참조6](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/그림2.png)

    (참조6)![참조6](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/참조6.png)

    1) input signal xi is normalized by batch normalization method 
    2) 1)을 거친 input signal is filtered by a graph convolution layer as defined in eq3. 
    3) process를 accelerate 하고 learning parameter를 regularize하기 위해 convoluted signal을 batch normalization method 를 통해 노말라이즈 한다. 
    4) RELU activation을 적용한다. 
    5) Average pooling을 적용한다. 

    2-5의 과정을 graph convolution layer라고 한다. 
    graph convolution layer를 두 번 거친 후 final feature map 이 fully connected layer의 input이 되고, 이것의 output이 h의  최종 output이다. 
    

* **Relation Network **

    ![참조6-2](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/참조6-2.png)
    last graph convolution layer의 output is represented as feature maps that were directly input to the relation network. 
    ![참조6](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/참조6.png)
 에서의 아웃풋과 classification label간의 cross-entropy가 final objective function으로 쓰인다. 
    ( 파라미터 초기화에 Xavier initialization technique (Glorot and Bengio 2010),
    parameter optimization에 Adam (Kingma and Ba 2014) optimization, 
    그리고 트레이닝은 mini batch training 을 사용한다) 

* **Hyper parameters** 

    - Graph convolution layer : 각각 32개의 convolution filters. 첫번째 layer 의 K = 10, 두번째 레이어는 2. Pooling size 는 둘다 2. 

    - Two fully connected layer : 각각 1024, 512 hidden nodes 로 구성. 

    - Relation Network : top 1000개의 edge 선택. MLP의 g function은 128, 128 hidden nodes로 구성된 2 개의 layer로 이루어져 있다. 

    - mini batch size = 100, learning_rate = 1e-3, L2 regularization coefficient = 5e-4

## 4. Results and Dataset 

### 4-1. Dataset 

- Gene list : RNA-seq based expression profiles of genes are extracted from TCGA breast cancer level 3 data. 총 57,292개의 gene 중 발현되지 않는 진 등을 빼고 4,303개의 cancel hallmark gene set 으로 골라내었다. 
- Patient classification label : PAM50 (367 Luminal A, 295 Luminal B, 165 HER2, and 254 Basal-like)
- Biological graph : STRING protein-protein interaction network. 

### 4-2. Breast cancer subtype classification

- Accuracy function : Y= real label, Yhat = predicted label, I is an indicator function. 
  ![수식7](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/수식7.png)
- CV : monte-carlo cross validation ( K fold 와 달리 test set/training set을 매 번 "randomly" 고르는 것) 
- training:validation = 90:10  
- The accuracies were averaged over data splits. (@@) 

### 4-3. Comparison of classification performance

![표1](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/표1.png) 

- top 3 에서 learning 하는 동안 Peak Accuracy가 나왔다고 언급함 : 어떤 의미가 있는지 .. ???? (@@) 
- 제일 낮은 GCNN + RN 과 proposed method와의 차이점은 수식 4(RN에서 모든 오브젝트 쌍을 고려한 것) 을 수식 5로 바꾸지 않았다는 점이다. 저자들은 이게 query가 없기 때문일 것으로 추측했고, 그래서 수식 5로 바꾼 접근이 성능 향상을 가져왔다고 생각했다. 

### 4-4. Consistency of tSNE visualization and PAM50 subtype prognosis

last convolution feature map 에 대한 tSNE plot을 그려 learned representation 이 환자들의 biological characteristic 을 반영하는지 확인해보았다. 
![그림4](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/그림4.png) 

흥미로운 점은 이 플랏에 나타난 서브타입들의 순서가 보통 breast cancer의 예후의 안좋음 순서(?) 와 일치했다. It is a well-known fact in the breast cancer clinical domain that Basal-like subtype has the worst prognosis, followed by HER2, Luminal B, and Luminal A. 또한 Basal-like는 다른 서브타입들과는 구별되는 molecular characteristics가 있는데, 플랏에서도 보면 다른 서브타입들과는  distinct하게 그려지는걸 볼 수 있다. 

raw gene expression 으로 tSNE를 그리면 이런 패턴을 관찰 할 수 없었고, 따라서 proposed method가 숨겨진 molecular properties를 잘 학습한다고 볼 수 있다. 

### 4-5. Survival analysis

Raw gene expression values 와 last graph convolution layer에서 dimension reduce된 feature map 두 가지 data에 대해 환자들을 2개의 그룹으로 클러스터링 하고 결과를 Kaplan Meier survival plot으로 그려보았다. 클러스터링은 Agglomerative hierarchical clustering with Ward’s criterion(어떤 objective function 에 맞게 hierarchical clustering - https://en.wikipedia.org/wiki/Hierarchical_clustering 하는 것.), 차원 축소는 tSNE를 사용하였다. 
![그림5](https://github.com/eunji6546/studying_ML/blob/master/Reviews/graph_CNN_RN/그림5.png)

feature map 으로 클러스터링 한게 p-value smaller than 0.05로 잘 갈렸다. 

## 5. Conclusion 

hybrid approach of relation network and graph convolution neural network can learn thecomplex molecular mechanisms underlying breast cancer cells. Cooperative patterns of genes and their associations도 잘 학습하기 위해 고안된 method였고, molecular characteristic을 잘 잡아내었다. multiple heterogeneous data source로 확장하기 위해 multi-view learning and transfer learning으로 모델을 확장해볼 계획이다. 