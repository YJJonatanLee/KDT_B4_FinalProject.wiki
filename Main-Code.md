# 모델 서빙
## [views.py](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/b4/views.py)

"""
def hair_style(image):
    """머리 스타일 분류
    Args:
        image (Image): 입력 이미지
    Returns:
        str: 헤어스타일 분류 결과(bald, braided, bun, long, longwave, medium, mediumwave, pigtails, ponytail, short, shortwave)
    """
    model = torchvision.models.efficientnet_b0(weights=None)
    model.classifier = nn.Linear(in_features=1280, out_features=11)
    dir = os.path.dirname(os.path.realpath(__file__)).replace('\\', '/') + '/static/b4/models/hairstyle_efficientnet.pth'
    model.load_state_dict(torch.load(dir, map_location = 'cpu'))

    preprocess = transforms.Compose([
        transforms.Resize((210, 280)),
        transforms.ToTensor(),
        transforms.Normalize([0.485, 0.456, 0.406], [0.229, 0.224, 0.225])
    ])

    image_tensor = preprocess(image)
    image_tensor = image_tensor.unsqueeze_(0)

    model.eval()

    output = model(image_tensor)
    _, pred = torch.max(output, 1)

    labels = ['bald','braided','bun','long','longwave','medium','mediumwave','pigtails','ponytail','short','shortwave']

    return labels[pred]
"""

'''
def front_hair_style(image: Image) -> str:

    """ 앞머리 스타일 분류
    Args:
        image (Image): 입력 이미지
    Returns:
        str: 헤어스타일 분류 결과(short, shortall, shortfront, shorthalf)
    """

    model = torchvision.models.mobilenet_v2(weights=None)
    dir = os.path.dirname(os.path.realpath(__file__)).replace('\\', '/') + '/static/b4/models/fronthair_mobilenetv2_0.pth'
    model.load_state_dict(torch.load(dir, map_location = 'cpu'))

    preprocess = transforms.Compose([
        transforms.Resize((210, 280)),
        transforms.ToTensor(),
        transforms.Normalize([0.485, 0.456, 0.406], [0.229, 0.224, 0.225])
    ])

    image_tensor = preprocess(image)
    image_tensor = image_tensor.unsqueeze_(0)

    model.eval()

    output = model(image_tensor)
    _, pred = torch.max(output, 1)

    labels = ['short', 'shortall', 'shortfront', 'shorthalf']

    return labels[pred]
'''

'''
def glasses_style(img):

  """
  안경 착용 유무 반환하는 함수
  img: 이미지
  """
  
  # 안경 분류
  glasses_dict = {0:"o", 1:"x"}

  # device 설정 (cuda:0 혹은 cpu)
  # device = torch.device("cuda:0" if torch.cuda.is_available() else "cpu")

  # model load
  dir = os.path.dirname(os.path.realpath(__file__)).replace('\\', '/') + '/static/b4/models/glasses_mobilenetv2-pretrained.pth'
  glasses_model = torchvision.models.mobilenet_v2(weights=None)
  fc = nn.Sequential(
      nn.Linear(1280, 512),
      nn.ReLU(), 
      nn.Linear(512, 128),
      nn.ReLU(), 
      nn.Linear(128, 32), 
      nn.ReLU(), 
      nn.Linear(32, 2)
  )
  glasses_model.classifier = fc
  glasses_model.load_state_dict(torch.load(dir, map_location = 'cpu'))
  # glasses_model.to(device)

  # 이미지 전처리
  preprocess = transforms.Compose([
        transforms.Resize((224, 224)),
        transforms.ToTensor()
    ])
  image_tensor = preprocess(img)
  image_tensor = image_tensor.unsqueeze_(0)

  # prediction
  glasses_model.eval()
  output = glasses_model(image_tensor)
  _, pred = output.max(dim = 1)

  return glasses_dict[pred.item()]
'''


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