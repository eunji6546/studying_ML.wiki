출처 (https://www.kaggle.com/khozzy/kobe-shots-show-me-your-best-model) 

데이터 중 shot_flag가 없는거 지움. 

    # Separate dataset for validation
    data_submit = data_cl[unknown_mask]

    # Separate dataset for training
    X = data_cl[~unknown_mask]
    Y = target[~unknown_mask]

### Variance Threshold 

많은 feature들 중 low-variance features를 지워주는애. This feature selection algorithm looks only at the features, not the desired outputs, and can thus be used for unsupervised learning. 

    threshold = 0.90
    vt = VarianceThreshold().fit(X) 
    
    #Find feature names 
    feat_var_threshold = data_cl.columns[vt.variances_ > threshold*(1-threshold)] 
    feat_var_threshold 

### Top 20 most important features 

* RandomForestClassifier 

    model = RandomForestClassifier() 
    model.fit(X,Y) 
    
    feature_imp = pd.DataFrame(model.feature_importances_, index=X.columns, columns=["importance"])
    feat_imp_20 = feature_imp.sort_values("importance", ascending=False).head(20).index 
    feat_imp_20 

* Univariate Feature Selection 
univariate .. each feature이 individually determine the strength of the relationship of the feature with the response인지 보는거 

    X_minmax = MinMaxScalar(feature_range=(0,1)).fit_transform(X) 
    X_scored = SelectKBest(score_func=chi2, k='all').fit(X_minmax,Y) 
    feature_scoring = pd.DataFrame( {'feature':X.columns, 'score':X_scored.scores_ })  
  
    feat_scored_20 = feature_scoring.sort_values('score', ascending=False).head(20)['feature'].values 
    feat_scored_20 

아직 univariate 의 의미를 잘 모르겠당 !! 하나의 피쳐와 아웃풋의 관계 같은걸까

* Recursive Feature Elimination 
Select 20 features from using recursive feature elimination (RFE) with logistic regression model. 

    rfe = RFE(LogisticRegression(), 20) 
    rfe.fit(X,Y) 
    feature_rfe_scoring = pd.DataFrame({'feature':X.colunms, 'score':rfe.ranking_ }) 
    # attribute ranking_[I]: the ranking position of the i-th feature.  
    feat_rfe_20 = feature_rfe_scoring[feasure_rfe_scoring['score']==1 ]['feature'].values 
    feat_rfe_20 

### Final Feature Selection 

    features = np.hstack([ feat_var_threshold, feat_imp_20, feat_scored_20, feat_rfe_20 ]) 
    features = np.unique(features) 
    print('Final features set:\n')
    for f in features:
        print("\t-{}".format(f)) 
 


