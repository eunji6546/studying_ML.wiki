1. 현재 cindex는 numpy기반으로 작성되어있고, 이 cindex가 콜백으로 불리우는 형태이며 objective function은 MSE를 사용하고 있음. 


 
   
       def __cindex(self, cen, surv, y_pred):

        N = surv.shape[0]
        Comparable = np.zeros([N,N])
        
        for i in range(N):
            for j in range(N):
                if cen[i] == 0 and cen[j] == 0:
                    if surv[i] != surv[j]:
                        Comparable[i, j] = 1
            
                elif cen[i] == 1 and cen[j] == 1:
                    Comparable[i, j] = 0
        
                else: # one sample is censored and the other is not
                    if cen[i] == 1:
                        if surv[i] >= surv[j]:
                            Comparable[i, j] = 1
                        else:
                            Comparable[i, j] = 0
                    else: # cen[j] == 1
                        if surv[j] >= surv[i]:
                            Comparable[i, j] = 1
                        else:
                            Comparable[i, j] = 0

        p2, p1 = np.where(Comparable==1)
        Y = y_pred

        c=0
        N_valid_sample = p1.shape[0]
        for i in range(N_valid_sample):
            if cen[p1[i]] == 0 and cen[p2[i]] == 0:
                if Y[p1[i]] == Y[p2[i]]:
                    c = c + 0.5
                elif Y[p1[i]] > Y[p2[i]] and surv[p1[i]] > surv[p2[i]]:
                    c = c + 1
                elif Y[p2[i]] > Y[p1[i]] and surv[p2[i]] > surv[p1[i]]:
                    c = c + 1
        
            elif cen[p1[i]] == 1 and cen[p2[i]] == 1:
                continue # do nothing - samples cannot be ordered

            else: # one sample is censored and the other is not
                if cen[p1[i]] == 1:
                    if Y[p1[i]] > Y[p2[i]] and surv[p1[i]] > surv[p2[i]]:
                        c = c + 1
                    elif Y[p1[i]] == Y[p2[i]]:
                        c = c + 0.5
                
                else: # cen[p2[i]] == 1
                    if Y[p2[i]] > Y[p1[i]] and surv[p2[i]] > surv[p1[i]]:
                        c = c + 1
                    elif Y[p1[i]] == Y[p2[i]]:
                        c = c + 0.5

        c = c*1.0 / N_valid_sample
        return c


- surv(y_true만이 아니라 전체가 필요하겠다) 
- y_pred 
- censored값이 필요하고,
얘네들 인덱스가 일치해야함.. 

그리고 비교를 2 dimension으로 for i in surv : for j : if i != j :  로 들어가야 하는데 
텐서플로우에서 어떻게 iteration과 같은 효과 얻어낼 수 있을 지. 
-> (keras) tensorflow backend operations 

model (loss = cutom ()
## 시도 1. 
def cindex(whole_surv, whole_censored):
    
    def custom_loss(y_true, y_pred):
        index = y_true[:,2]
        censored = y_true[:,1]
        y_true = y_true [:,0]
        y_pred = y_pred[:,0]

이런 식으로 y_true에 센서드랑 해당 배치의 인덱스 값을 넣어줘보자 ... !!! 

iterate whole censored :



