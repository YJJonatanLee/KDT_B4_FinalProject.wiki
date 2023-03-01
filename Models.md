# 모델 소개
1. Resnet
* 일반적인 cnn 구조에 skip connection을 활용한 residual block을 도입한 모델.
* Residual block을 활용하여 깊은 모델 구조에서 발생할 수 있는 gradient vanishing 문제를 해결할 수 있으며, 안정적으로 깊은 모델을 만들어 성능향상에 기여할 수 있음.

2. Mobilenet
* convolution 구조를 depthwise separable convolution 구조로 대체하여 파라미터 수를 줄인 모델.
* 더 적은 파라미터로도 좋은 성능을 낼 수 있음.

3. Shufflenet
* mobilenet의 구조를 바탕으로, 1x1 pointwise convolution의 연산량을 줄이기 위해 pointwise group convolution을 사용.
* pointwise group convolution에서 채널간 정보 교환이 없다는 점을 극복하기 위해 채널을 섞어주는 channel shuffle을 도입.
* 더 적은 파라미터로도 좋은 성능을 낼 수 있음.

4. Efficientnet
* 모델의 깊이, 너비, input image의 해상도의 최적의 조합을 효율적으로 만들 수 있는 compound scaling 방법을 사용.
* 기존 경량화 모델들 보다 더 작은 크기의 모델로도 더 나은 성능을 보여줄 수 있는 모델.

# Augmentation

# 성능 비교

# 결과

# API