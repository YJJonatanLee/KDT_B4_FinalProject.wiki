# 모델 소개
## Resnet
* 일반적인 cnn 구조에 skip connection을 활용한 residual block을 도입한 모델.
* Residual block을 활용하여 깊은 모델 구조에서 발생할 수 있는 gradient vanishing 문제를 해결할 수 있으며, 안정적으로 깊은 모델을 만들어 성능향상에 기여할 수 있음.

## Mobilenet
* convolution 구조를 depthwise separable convolution 구조로 대체하여 파라미터 수를 줄인 모델.
* 더 적은 파라미터로도 좋은 성능을 낼 수 있음.

## Shufflenet
* mobilenet의 구조를 바탕으로, 1x1 pointwise convolution의 연산량을 줄이기 위해 pointwise group convolution을 사용.
* pointwise group convolution에서 채널간 정보 교환이 없다는 점을 극복하기 위해 채널을 섞어주는 channel shuffle을 도입.
* 더 적은 파라미터로도 좋은 성능을 낼 수 있음.

## Efficientnet
* 모델의 깊이, 너비, input image의 해상도의 최적의 조합을 효율적으로 만들 수 있는 compound scaling 방법을 사용.
* 기존 경량화 모델들 보다 더 작은 크기의 모델로도 더 나은 성능을 보여줄 수 있는 모델.

# Augmentation

## transforms.RandomHorizontalFlip()
<pre>
<code>
transforms.RandomHorizontalFlip(p=0.5)
</code>
</pre>
* 이미지를 좌우반전한다.
* 확률의 기본값은 50%로, p 옵션으로 확률을 조정할 수 있다.

## transforms.RandomRotation()
<pre>
<code>
transform = transforms.RandomRotation(30)
</code>
</pre>
* 주어진 각도(degree)에 랜덤하게 회전시킨다. 
* 각도는 (-degree, +degree) 사이만큼 회전한다.
* center 옵션으로 회전의 중심점을 지정할 수 있다.

## transforms.Normalize()
<pre>
<code>
transforms.Normalize([0.485, 0.456, 0.406], [0.229, 0.224, 0.225])
</code>
</pre>
* 주어진 각도(degree)에 랜덤하게 회전시킨다. 
* 각도는 (-degree, +degree) 사이만큼 회전한다.
* center 옵션으로 회전의 중심점을 지정할 수 있다.

## transforms.RandomAffine()
<pre>
<code>
transform = transforms.RandomAffine(180, shear=20)
</code>
</pre>
* Affine 공간에서 RandomRotation과 같이 degrees를 받아서 회전시킨다.
* shear같이 기울이는 옵션도 있다.

## transforms.RandomCrop()
<pre>
<code>
transform = transforms.RandomCrop((210, 280))
</code>
</pre>
* (width, height)의 잘라낼 크기를 설정하면, 그 크기만큼 랜덤으로 잘라낸다.
* crop의 크기가 이미지의 크기보다 크면 에러가 난다.

## transforms.RandomErasing()
<pre>
<code>
transform = transforms.RandomErasing()
</code>
</pre>
* 랜덤한 부분을 박스 모양으로 지운다.
* 확률에 따라서는 지우는 부분이 없을수도 있다.
* 이 함수는 PIL image에 바로 적용할 수가 없기 때문에, 반드시 tensor로 변환해서 써야한다.
* scale 옵션으로 지울 크기를 조정할 수 있고, ratio 옵션으로 박스의 비율 범위를 조정한다.
* value 옵션은 RandomPerspective 함수의 fill과 같다.

## transforms.AutoAugment()
<pre>
<code>
transform = transforms.AutoAugment(transforms.AutoAugmentPolicy.IMAGENET)
</code>
</pre>
* 파이토치 내부적으로 정의하고 있는 정책(IMAGENET 등)을 사용해서 자동으로 Augmentation 할 수 있다.

# 성능 비교
## 1. 앞머리 분류모델 선정
<img width="603" alt="스크린샷 2023-03-01 오전 11 34 56" src="https://user-images.githubusercontent.com/46258521/222030547-108d09c8-a11f-4035-aec3-f2fbcd983e0d.png">

* efficientnet, mobilenet, resnet, shufflenet을 앞머리 분류 task에 적용.
* 실험 결과, 선정한 네 모델 중 가장 정확도가 높고 loss가 낮은 모델은 shufflenet으로, 97.9%의 정확도와 0.03의 loss값을 보임.
* 따라서 앞머리 분류 task에서 shufflenet을 선정

## 2. 헤어스타일 분류모델 선정
<img width="600" alt="스크린샷 2023-03-01 오전 10 22 26" src="https://user-images.githubusercontent.com/46258521/222030436-0f4e95c8-96e9-400d-97ff-05e694dd2789.png">

* efficientnet, mobilenet, resnet, shufflenet을 헤어스타일 분류 task에 적용.
* 실험 결과, 선정한 네 모델 중 가장 정확도가 높고 loss가 낮은 모델은 efficientnet으로, 97.6%의 정확도와 0.0의 loss값을 보임.
* 따라서 앞머리 분류 task에서 efficientnet을 선정

## 3. augmentation을 통한 헤어스타일 분류모델 일반화
### 분류모델 일반화 방법
* 수집한 Dataset 이외에 다른 test dataset을 만들어 헤어스타일 분류모델의 일반화 성능이 어떻게 되는지 측정한다.

### augmentation 추가 적용 이전
![image](https://user-images.githubusercontent.com/46258521/222032173-ae95c12b-f1e1-4859-815d-a6c3828c4a7e.png)
* Input Data 2배 증가시킴
* 각각의 Data에 좌우반전, 30도 회전, 정규화 적용함
* 일반화 성능은 정확도 61%, loss값은 1.71

### augmentaion 추가 적용 이후
![다운로드](https://user-images.githubusercontent.com/46258521/222032266-23afd8c8-e9b8-4d2d-9167-3f842ce13667.png)
* Input Data 3배 증가시킴
* 각각의 Data에 (좌우반전, 아핀 변환, 정규화), (랜덤크롭, 좌우반전, 30도 회전, 부분 지우기, 정규화), (autoaugment, 정규화) augmentation 적용
* 일반화 성능은 정확도 73%, loss값은 1.05

# 결과

# API