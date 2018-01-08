## Directory

```
- ref
- data (002common만 따로 옮겨두기) 
    - 002common* 
    - filtered_pid.txt
    - overlap_sampleID_LUAD.txt
    - overlap_sampleID_LUSC.txt
- src 
    - preprocess.py
    - variables.py
    - train_bayesian_nn.py 
    - autoencoder.py
    - *.sh 
- model
- result

```

## Preprocess 

필요한 pickle 파일을 한꺼번에 생성. 
002common 데이터를 보면(DNA methyl은 sd17만 사용했다), 두 가지 cancer type과 세 가지 feature type이 존재한다. 
6가지 (cancer type, feature type)을 여러 가지 방법으로 묶어 preprocess data를 생성해보았다. 

- reduction : 대략 2만5천개의 feature를 그대로 사용하거나(raw), pca, ae로 줄였다. 
- concat : 6가지를 각각, 따로 저장하거나('each'), 한 캔서 타입에 대해 모든 피쳐타입을 묶어버리거나('feature_concat') 한 피쳐타입에 대해 모든 캔서타입을 묶거나('cancer_concat'), 다 묶어보았다('all').

![그림](그림주소) 


## Train_bayesian_nn.py 

### run 
```
$ python train_bayesian_nn.py -g [gpunum] -m [method] -v [model] -input [reduction] -mode[concat_type] 

[method] : method for survival val. choices=["div", "log", "none"]
[model] : nn model type. choices=['V1', 'V2'],
[reduction] : data reduction type. choices=['raw', 'pca', 'ae'],
[concat_type] : data concat type. choices=['each', 'feature_concat', 'cancer_concat', 'all']

```

### bayesian optimization 

- 조절되는 파라미터 : dropout rate, hidden dimension of NN model. 
- test 데이터 80개에 대한 cindex값이 result score. 
- iteration 40회. 
- ./BO_Result_*.txt 에 iteration 에 따른 [cindex, dropout rate, hidden dim] 저장. 


### variables.py 

### model 

- auto encoder for feature reduction 
- V1 
- V2 
- V1과 V2 training 후 [trn score, dev score, test score] 는 /result 에 저장되어있음. 