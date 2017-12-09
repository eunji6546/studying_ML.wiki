http://sanghyukchun.github.io/99/#conclusion
을 보고 공부. 수식을 다 이해하긴 어렵지만, 일단 grid 로 optimal 한 hyper parameters를 찾는 것 보다, initial 한 random 에서 부터, 현재까지 관측한 데이터들을 바탕으로 다음에는 어떤 지점을 관측해서 블랙박스인 target function의 maximum을 찾아내는 방법이다. 

https://github.com/fmfn/BayesianOptimization
스타를 드리옵고 설치, 두 가지 노트북을 보고 대충 어떻게 쓰는지 파악해본다. 

이제 서바이벌 코드에 적용해보기!

첫번째 막힘 : score를 리턴하는 Custom Objective function 을 정의해서 BayesianOptimization 에 넣어 줘야 하는데, 여기에 y_pred로 들어가는 값이 Dense 자체인 것 같다. ..