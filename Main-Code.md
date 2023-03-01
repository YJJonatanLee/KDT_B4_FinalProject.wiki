# 모델 서빙
## [views.py](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/b4/views.py)
# Start page & Loading page
## [views.py](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/b4/views.py)
### start_page
* start_page에서는 face_recognition, hair_style, glasses_style, front_hair_style함수로부터 얻은 특징들을 result라는 딕셔너리로 정리하고 create_character 함수로 캐릭터를 생성하는 일을 한다.
 face_recognition를 통해 얼굴 비율, 표정, 머리색, 얼굴색, 얼굴 크롭 위치, 얼굴 존재 여부를 알 수 있다.
```python
face_box=(0,0,0,0)
result['face_lenth'], result['emotion'], result['hair_color'], result['face_color'], face_box, exist = face_recognition(img_path)

```
* 얼굴이 존재할 경우(exist == 1)에만 사용자로부터 받아온 이미지를 face_box크기만큼 크롭하고 hair_style, glasses_style, front_hair_style를 통해 헤어 스타일, 안경 유무, 앞머리 스타일에 대한 정보를 받아온다. 이후  create_character를 통해 캐릭터를 생성한다.
```python
if exist == 1:
	image = Image.open(img_path).crop(face_box).convert('RGB')
	image.save('media/origin_img/img.png')
	# 헤어스타일 모델 적용 결과
	result['hair_style'] = hair_style(image)
	# 안경 모델 적용 결과
	result['eye'] = glasses_style(image)
	# 앞머리 스타일 모델 적용 결과
	result['front_hair_style'] = front_hair_style(image)
	create_character(result, id)
```
## [start.js](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/b4/static/b4/js/start.js)
## [start.css](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/b4/static/b4/css/start.css)
# Share page
## [views.py](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/b4/views.py)
## [share_page.html](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/templates/share_page.html)
# Color chage page
## [views.py](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/b4/views.py)
## [bg_color.html](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/templates/bg_color.html)