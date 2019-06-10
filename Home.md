Welcome to the FWC wiki!
1. VM 파라미터 조정 : lamda_pls (실제 값과 계측값 오류를 고려한 반영 비율)
   R2R 파라미터 조정 : ^1 (전체 FDC variable 흐름 반영) ^2 drift 흐름 반영 비율
   
2. 공정의 변동성 및 변화에 강건한 공정 관리를 하기 위한 방법론은 대표적으로 
   (1) 공정 레시피를 보정하는 방법, 사전 제어 방식 (R2R) => R2R 파라미터 보정
       : VM이 정확하지 않기 때문에 현재 값의 비중을 줄여라.....
   (2) FDC를 수행하기 위한 관리도의 관리한계선을 보정, 사후 제어 방식 (FDC) : FDC 관리한계선 (UCL, LCL) 을 보정하라.

3. 이전 값 반영을 0.05로 해주었는데.. 
   어떨 때 반영해야 할까?
   
4. 유지보수 이벤트가 올때는 Global 관점에서 어떻게 해야 할까?


Main 생각은 다음과 같다.. Global Health Check로써 VM은 아래와 같이 사용될 수 있다.
아래는 cascade 형태로 VM마다 적용 가능하다.

1. 신제품 양산 혹은 새로운 설비 도입시 
   - VM과정에서 actual - virtual metrology gap을 활용한 이벤트 
   초기 개별 공정 모니터링 -> 영향도 분석해서 모델링 찿아가는 과정이 필요한데.. 두개의 모델링을 함께 돌린다. 이때 알람을 활용
   -> 첫번재 케이스 사용  (khan+나의 아이디어)
   
2. 어느정도 이전공정을 반영한 모델링이 안정화 baseline
   -> 파라미터 조정 시기, VM과 R2R 적용
   -> 두번째 케이스 모델링 (khan 논문)

3. 모델링 운영 시기
   1) 모델링 정확도 떨어질 때
      만약 이전공정의 정확도가 낮다면 off시킨다..  Off시키면 다음 프로세서에게 반영하지 말라고 notify를 준다.
      그리고 R2R에게 현재 반영 비율을 낮게 준다라고 시키면 좋지 않을까?
   2) Detail한 휴리스틱 Policy 반영
      - 이전 공정의 CD 값이 연속적으로 2개가 기준치보다 높으면.. 이 다음 공정 VM에 경고 이벤트를 발생시키고.. 
        해당 공정에서도 CD 값이 이전 공정보다 높다면 이전 공정의 파라미터 변경을 시도 한다. 
	  - Critical Event 발생시에는 VM Sampling을 늘린다. 
	    4개중에 (1, 4)가 연속적 증가로 처음과 끝 1.5배 이상으로 높아진 상황에서, FDC 기준치보다 커질 경우, 이전공정을 sampling 한다.
	  - u(k) Recipe가 평균보다 높으면 FDC Control Limit 변경해야 함
	  
   3) FDC에 관리한계선 보정의 case는 무엇이 있을까? 	
   4) 유지보수이벤트가 발생 후, 다음공정에는 뭐라고 알리지? 
      전공정의 유지보수 이벤트가 있을시, 현재거 더 많이 반영하라라고 VM2VM ,CBM

이러한 Inter-Process VM 활용 처럼, TTTM 등도 고려해 볼 수 있겠다.


1. 단일공정에서 이전공정을 본다면 더 좋은데.. 안봐서 불량이 발생할 수 있다..
  - 이런 상황에서는 두개의 공정을 가지고 가면서 알람 (weight 변경, sampling 변경)을 줄 수 있다.
2. 이 후, 어느 정도 정확도가 높아진다면..
   1) 만약 이전공정의 정확도가 낮다면 off시킨다..  Off시키면 다음 프로세서에게 반영하지 말라고 notify를 준다.
      그리고 R2R에게 현재 반영 비율을 낮게 준다라고 시키면 좋지 않을까?
   2) 이전 공정의 CD 값이 연속적으로 3개가 기준치보다 높으면.. 이 다음 공정 VM에 경고 이벤트를 발생시키고.. 
      해당 공정에서도 CD 값이 계속 높다면 이전 공정의 Sampling 수를 늘려 확인하는 작업이 필요하지 않을까?



mape로 하면.. 10개 lot에 대해

Process-1의 Dynamic Sampling
Process-2에서 
1) Process-1 10개 lot에 대해 MAPE가 50% 미만 :(실제값 - 예측값)/실제값 * (100%/n)
2) 1)을 반영한 Process-2가 비정상 (VM-R2R-Process-1 VM)이 Spec-out일 경우에 (UCL, LCL 필요)
   ==> Process-1 Dynamic Sampling 해라.
   1)을 반영하지 않는 Process-2가 정상 (VM-R2R) ==> 반영하지 않는다. (UCL, LCL 필요)
   
위에 대로 진행했을때 문제점 그래프와 반영했을 때 그래프를 보여준다.

2) Process-2 R2R-VM-Process-1반영 결과 Spec-out일때 (UCL, LCL 필요)
3) 10개 lot에 대한 (Target - y) * f1 평균 +-3시그마


1. MAD (Mean Absolute Deviation) : Sum of|A - F|/n
2. RMSE : 에러가 예측하려는 크기에 의존적인 에러 존재
          https://brunch.co.kr/@chris-song/34
3. MAPE (Mean Absolute Percent Error) : MAD
   - MAPE는 scale에 민감, 실제 값이 0 근처의 값에서는 사용하기 어려움
   - http://blog.naver.com/PostView.nhn?blogId=wjn21&logNo=220678061744&parentCategoryNo=&categoryNo=12&viewDate=&isShowPopularPosts=false&from=postView
   - RMSE의 크기 의존적인 부분의 단점을 커버
   - 이 단점에 대응하기 위해 MPE도 추가로 확인하는게 좋음
4. MPE (Mean Percent Error)
5. R-square

왜 논문의 프로세스 흐름의 Figure를 보면 전공정의 Actual 값이 R2R에 들어가는가?
==> VM2VM으로 활용될 수 있으며 [Fig.4], 모든 공정 실행에 VM 결과를 사용하게 되면, 다음은 APC 패러다임에서 
    VM 결과를 이용한 Wafer 레벨의 R2R Controller 활성화 관점
Khan 논문은 FD 모델을 활용하여 VM 모델 수립하여 예측하는 예제를 먼저 보여주고,그다음 R2R로 dEWMA를 반영하였다.
첫번째 논문은 여기서 끝났고, 두번째 논문은 Processs-1 R2R 결과를 가지고 Process-2의 VM을 반영한다음 R2R은 VM결과를 활용하였다.
1. Process-1의 VM 결과값을 Process-2의 VM으로 반영하는가? 아니다.
2. 아님 Process-1 VM-R2R 결과 값을 Process-2의 VM으로 반영하는가? 맞다.

1. 10개의 Lot 중 1개만이 Actual과 Predict의 오차를 계산한다. 그러면 나머지 9개는 무엇으로 채우는가? 
   전 Lot 단위 학습한 모델로 FD 파라미터가 들어올 때, 예측하여 수행한다. 즉 10개는 예측 값이다.
2. 9개의 Actual값은 실제 모르는가? 안다. 왜냐하면 시뮬레이션에서 실제 값을 계산하기 때문이다.
   ==> 이 값을 가지고 Khan논문은 그래프 3개를 그리는 것이다.