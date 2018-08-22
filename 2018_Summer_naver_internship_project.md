# 과제 정리 

## 1. 했던 것 정리 
`과제 목표 : 블로그 글 데이터로 "AA지역의 BB전문가" 찾기 `

### 1) Data 
- blog data : gdid  adddate  **title  contents**  sid url  thumbnail  userid  comment_key  출처 **tagname  ctgcode** author_nick  profile_img  cafe_id cafe_name  comment_cnt  **cscoreAuthor  user_crank  doc_crank map_sid**
- sid data (local/coll) : 업체의 rcode, cid, ctg tags 

### 2) Feature 생성 과정 

- 블로그 글마다 각각의 post score 생성 (Contents 와 keyword의 관련성) 
	-  tf-idf값 top5 단어를 뽑아 keyword vector(BB를 w2v)와의 cosine simiarity 구해 weighted sum 
	- 블로그 글의 title, tags와도 cosine similarity 구함. 
	- map을 첨부하였으면 가산점 
- doc_crank와 cosine similarity weighted sum 
- User가 쓴 글 중 해당하는 sid의 갯수, 비율 
	
- 최종  User당 11개의 features 
	-  Features : post_score_mean, var, max, min, doc_crank_mean, var, max, min, sid_in_AA, sid_total, sid_ratio    

### 3. 학습 Data 
`어떤 지역의 '카페, 여행, 권투, 무에타이, 요가, 네일아트, 술' 전문 블로거를 찾아보려고 했다` 

- Feature :  2)와 같이 11 column의 Feature 생성
- Target data : demo의 user collection에서 user의 주제 점수 + 지역 점수 + 작가 점수, sort해 사용. 

- Feature와 Target 에서 중복되는 user만 사용했음
	- 지역까지 고려하니 user collection과 겹치는 주제가 **카페, 여행**뿐이었다. 
	- 다른 카테고리와 지역 데이터를 만들어야 했지만 시간이 부족해서 여기서 멈췄다. 
	- target data가 완벽하게 reliable하지 않기 때문에 한 task에 대한 랭킹을 다시 쪼개어 사용했다. 
![IMG_0156.JPG](/files/0a705587-6557-1d06-8165-5b5ca9b92c42)

### 4. Trials 

- Model : (Fully Connected) ZeroHiddenNN or OneHiddenNN (Decision tree는 사용해보지 못함) 
- Optimizer : Adadelta Adam Adagrad RMSprop 
- Loss Function : MSE or WARP(Weighted approximate rank pairwise loss) 

### 5. Result 

뚜렷한 의미를 찾을 수 없음. 

Task 성남시 분당구 카페 
Target top5 : 
https://blog.naver.com/ksojune 
![ksojune.PNG](/files/0a705587-6557-1d06-8165-5c738210711d)
https://blog.naver.com/nyyii   
![nyyii.PNG](/files/0a705587-6557-1d06-8165-5c739fae7121)
https://blog.naver.com/lynea  
![lynea.PNG](/files/0a705587-6557-1d06-8165-5c73c7a17125)
https://blog.naver.com/khsnsy 
![khsnsy.PNG](/files/0a705587-6557-1d06-8165-5c7402077129)
https://blog.naver.com/jeonghyewon 
 ![jeongjyewon.PNG](/files/0a705587-6557-1d06-8165-5c741f56712d)
Predication top5 :
https://blog.naver.com/haiddli (210->0)  
https://blog.naver.com/kyungha926 (1216->1)  
https://blog.naver.com/gg12200 (642->2 ) 
https://blog.naver.com/jinny_0104 (1127->3)  
https://blog.naver.com/chumi_90 (1949->4)

Task : 노원구 여행 
Target top 5 : 
https://blog.naver.com/youngrb 
https://blog.naver.com/ds1fus  
https://blog.naver.com/cjdtla002   
https://blog.naver.com/jss19732    
https://blog.naver.com/333goo 

Prediction top 5 :
https://blog.naver.com/babtol2000 (123->0)   
https://blog.naver.com/dldmlqhr (422->1 )
https://blog.naver.com/2000ksjs (994->2) 
https://blog.naver.com/metracool (7934->3)   
https://blog.naver.com/vnddns56 (1344->4) 
-----


## 2. 한계 & 평가 & 개선 방향

### Target Data

- 평가 : Target data 생성에서 주제, 지역, 작가 점수를 더해 사용했는데, 각기 다른 의미를 가진 점수를 더해버렸다는 점에서 굉장히 잘못된 과정이었던 것 같다. Target data를 먼저 계획, 생성하고 나머지를 진행했어야 했다. 
 
- 한계 : 정답 데이터를 꾸리기가 힘들다. 1) 네이버 블로그에도 참조할만한 블로거 랭킹이 없었고, 2) 현재처럼 demo data에서 미리 계산된 주제 score를 가지고 학습할 수 있는데, 이 경우에는 주제에 따라 상위에 랭크된 유저일지라도 전문가가 아닌 것처럼 판단되는 케이스가 있다. (ex, 채식뷔페는 상위 랭커들이 비건 등 채식 마니아인데 고기뷔페 상위 랭커는 맛집 블로거다)

- 개선 방향 : 1) 사람들이 지역 전문가를 찾게되는 키워드/카테고리와, demo의 주제마다 랭킹이 의미가 있는지도 파악해야 하고, 2) reliable한 target data를 쓰는 모델 (상위 tf-idf vectors로 해당 유저의 주제 비율 찾는 모델 -> 그 벡터의 similarity로 전문가 찾는다던가)을 쓰는 편이 좋을듯하다. 3) 일반적으로 어떤 주제에 대해 전문가를 많이 찾는지 분석할 수 있는 방법이 있으면(검색 로그를 볼 수 있으면) 이 과정이 제일 선행되어야할 것. 

### Features 
- 평가 : User가 써온 (업체 정보가 포함된)글에 대해 과도하게 압축된/뭉개진 값을 feature로 사용하고 있다. 
- 개선 방향 : 적어도 기간으로 쪼개거나, 벡터로 담아낼 것 (글의 주제 / 지역 / tf-idf 단어들의 history를 담을 수 있게, RNN으로 sequential -> n짜리 벡터로 만들거나, CNN으로 vector matrix를 n짜리 벡터로 만드는 등 feature를 좀 더 풍성하게 (?) 만들어야 할 것 같다. 
+ 글의 tf_idf만 쓰였는데, 유저관점에서의 tf_idf를 추가하면 유저의 주제를 나타낼 수 있을 것 같다.
+ 블로그에서 유저들이 직접 글을 분류한 카테고리명도 주제 / 지역 기반이 많았다. 본인을 설명하는 피쳐로 사용할 수 있을 것 같다. 

### Data 
- 평가, 한계 : 유저가 쓴 글에서만 피쳐를 뽑아오고 있다. Contents만 사용해서 의미있는 결과를 얻기는 힘들 것 같다. 
- 개선 방향 : 다른 유저들과의 interaction이나 peer review등 Active한 댓글과 대댓글 관계나 클릭, 조회 등 유저들의 평가가 들어가는게 좋을 것 같다. 

### Model 
- 평가 : 어떤 글이든 지역에 관련된 글을 집중되게 많이 쓰는 사람 중 키워드와 유사도가 큰 사람이 지역 전문가일거라고 생각했고 지역에 비중을 크게 두었었다. 그런데 지역보다 주제에 특화된 사람을 찾아내는게 '전문가'라는 점에 더 부합하는 것 같다. 
- 개선 방향 : 유저의 tf-idf -> 주제 카테고리 예측 등 블로거를 주제에 매핑할 수 있는 모델을 먼저 만들고, 그 이후에 지역을 고려하는게 좋을 듯 
+ 혹은 아주 다르게,
어떤 분야의 마니아급인 사람들의 블로그 글 댓글을 보면 


-----