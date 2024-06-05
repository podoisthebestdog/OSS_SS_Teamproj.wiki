# **#1**
### 과적합 차량 사회적 이슈 조사
* 기사
  >[무시무시한 과적 화물차…벌금은 고작 '20만 원'](https://www.newsis.com/view/?id=NISX20240427_0002715560&cID=10201&pID=10200)

  >[화물차 정비불량 단속 두달간 775건 입건…과적 1000건 적발](https://news.heraldcorp.com/view.php?ud=20240501050019)

  >[‘오차 58% 과적단속기’ 총리실 “감사 지시”…15곳 가운데 11곳은 교체](https://news.kbs.co.kr/news/pc/view/view.do?ncd=7961160&ref=A) [(보도자료)](https://www.korea.kr/briefing/pressReleaseView.do?newsId=156629899&call_from=rsslink)
* 논문
  >[이창목,전왕수,and 이상용. "Yolo와 후처리 알고리즘을 이용한 실시간 적재/과적차량 판단 시스템." 한국지능시스템학회논문지 33.5 (2023): 414-422.](https://www.riss.kr/search/detail/DetailView.do?p_mat_type=1a0202e37d52c72d&control_no=55140c1a1002ad9c47de9c1710b0298d)
 
  >[Yolo와 후처리 알고리즘을 이용한 실시간 적재과적차량 판단 시스템.pdf](https://github.com/podoisthebestdog/OSS_SS_Teamproj/files/15304105/Yolo.pdf)

  >[객체 인식 모델을 활용한 적재 불량 화물차 탐지 시스템.pdf](https://github.com/podoisthebestdog/OSS_SS_Teamproj/files/15304098/default.pdf)

  >[학습 기반 영상처리 분석을 통한 적재불량 차량 단속 시스템 개발.pdf](https://github.com/podoisthebestdog/OSS_SS_Teamproj/files/15304111/default.pdf)

  >[Identifying the Weight of a Moving Vehicle using Computer Vision](https://ijrpr.com/uploads/V4ISSUE12/IJRPR20573.pdf)


* 통계자료
  >  [과적 단속실적(2018년~2023년 9월)](https://github.com/podoisthebestdog/OSS_SS_Teamproj/blob/main/research%20data/%EA%B3%BC%EC%A0%81%20%EB%8B%A8%EC%86%8D%EC%8B%A4%EC%A0%81(2018%EB%85%84~2023%EB%85%84%209%EC%9B%94).csv), 공공데이터포털

  >  [ETC_제한차량 단속실적(총괄)(2007년~2023년)](https://github.com/podoisthebestdog/OSS_SS_Teamproj/blob/main/research%20data/ETC_%EC%A0%9C%ED%95%9C%EC%B0%A8%EB%9F%89%20%EB%8B%A8%EC%86%8D%EC%8B%A4%EC%A0%81(%EC%B4%9D%EA%B4%84)(2007%EB%85%84~2023%EB%85%84).csv), 한국도로공사 고속도로 공공데이터포털

### 서비스설계
- 서비스의 기능
  >  과적합 차량 이미지인식 및 차량번호 인식

  > 차량번호 저장 및 출력

- 예상 서비스 사용자/기관 
  > 도로교통부

- 서비스의 기대효과  
  > 과적차량의 수를 감소시켜 과적차량으로 인한 교통사고 건수 감소 
  > 도로패임현상 완화를 통한 도로수리비용 감소


***
# **#2**
데이터 가용성 분석
- 필요한 모델 및 모델에 fitting하기 위한 데이터 조사

  >[과적차량 도로 위험 데이터](https://aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&dataSetSn=530) - jpg

  >[차량 번호판 인식 데이터](https://aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=172)

  >[roboflow](https://universe.roboflow.com/search?q=overload%20vehicle)
  : YOLOv8 등 모델에 맞는 포맷의 데이터 다운 및 커스텀 데이터 생성 가능

- 데이터의 형식(이미지/텍스트, 과적 차량의 종류 및 분류기준, 필요수량)

***
# **#3**
팀원 역량 분석 및 업무분담

* 이윤우
  >
  >

* 장현민
  >
  >

* 황지민
  >
  >

***
# **#4**
개발도구 분석
(모델에 사용된 library, 언어, 알고리즘 분석)
  > [facebook_object-detection-model_detectron](https://github.com/podoisthebestdog/detectron2)
    : 영상이미지 기반 객체분석모델

  > [yolov5](https://github.com/ultralytics/yolov5) : 영상인식을 위한 모델학습훈련용 모델 

  > [CRAFT-pytorch](https://github.com/clovaai/CRAFT-pytorch) 
    : 이미지 기반 텍스트인식 및 출력 모델(색상화소)

  > [EasyOCR](https://github.com/JaidedAI/EasyOCR?tab=readme-ov-file) 
    : 이미지 기반 텍스트인식 및 출력 모델 (NLP)

  > [Vehicle-CV-ADAS](https://github.com/jason-li-831202/Vehicle-CV-ADAS) 
    : 영상이미지 기반 차종인식(버스, 승용, 트럭) 및 거리계산 기반 동작명령모델

  > [Vehicle-Number-Plate-Detection-using-Yolov5](https://github.com/mnusrat786/Vehicle-Number-Plate-Detection-using-Yolov5) 
    : 이미지 기반 차량 번호 인식 모델

  > [YOLOv8](https://github.com/ultralytics/ultralytics?tab=readme-ov-file)
    : 이미지(jpg) 및 동영상(mp4)의 객체 탐지 모델
***
# **#5** 
개발 일정 관리 및 버전 관리 (Github 기반 공유)

***
# **#6** 
개발 결과 검증 및 디버깅(개선)
