# 프로젝트 설계
## 서비스 시나리오 
![image](https://user-images.githubusercontent.com/37619294/214480191-d81af4c1-3551-439d-98b1-6f740f471490.png)
## Use Case Diagram
![image](https://user-images.githubusercontent.com/37619294/214480243-cef62ac5-8579-4019-8f2f-b46fc94299bf.png)
## 기술스택
- language : python 3.6
- front_end + back_end : Django 4.1.2
- DB : SQLite3 3.36
- 웹 서버 :  Amazon linux2 
- 모델 서빙 : pytorch

# Documentation
## 서비스 소개
## 페이지 소개
## 기능 소개
- 카메라 및 갤러리
	- 사용자의 카메라와 갤러리에 접근하여 사진을 받아올 수 있다,
- 캐릭터 생성
	- 각종 AI모델과 API를 통해 특징을 뽑아와 캐릭터를 생성한다.
- 로딩
	- 캐릭터가 생성되는 동안 텍스트 애니메이션과 로딩바를 보여준다.
- 배경 색 설정
	- 사용자가 12가지 색상 중 하나를 배경색으로 설정할 수 있게 해준다. 
- SNS 공유
	- face book, twitter를 통해 결과 이미지를 공유할 수 있다.
- 링크 복사
	- 결과 페이지 링크를 복사할 수 있다.
- 이미지 저장
	- 결과 이미지를 '네모네모.png'로 저장한다.
## Members & Roles
| 멤버 | 역할 | github |
|--|--|--|
| 이영준 | 데이터 수집 및 라벨링 | [@YJJonatanLee](https://github.com/YJJonatanLee) |
| 임동윤 | 서버 구축 및 배포 | [@spade8](https://github.com/spade8) |
| 주소미 | frontend & backend(Django), 디자인 | [@som2303](https://github.com/som2303) |
| 김보섭 | frontend & backend(Django) | [@platypus46](https://github.com/platypus46) |
| 공통 | AI 모델 설계 및 구현, 데이터 및 모델 개선 | -  |
## Tools
## Database
### code
<pre>
<code>
class Photos(models.Model):
id = models.AutoField(primary_key=True)
uuid = models.CharField(default='',max_length=100,null=True)
origin_photo = models.ImageField(upload_to="origin",null=True)
converted_photo = models.ImageField(upload_to="converted",null=True)
background_color = models.CharField(default='#ffffff',max_length=10,null=True)
background_photo = models.ImageField(upload_to="background",null=True)
</code>
</pre>

| 이름 | 설명 |
|--|--|
| id | 사용자 구분을 위한 id 값 |
| uuid | 사용자 구분을 위한 uuid 값 |
| origin_photo | 사용자가 입력한 이미지 |
| converted_photo | 생성한 이미지 |
| background_color | 사용자가 선택한 배경색 |
| background_photo | 최종 이미지 |

# Models
## 모델 소개
## 모델 선정
## Augmentation
## 성능
# API
# References
- Naver API(face recognition)
- Pytorch
# Main Code
# Limitation
 - 학습 데이터와 실제 데이터의 차이로 성능 차이가 있을 수 있다.