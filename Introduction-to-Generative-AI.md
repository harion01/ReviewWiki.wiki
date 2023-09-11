교육  URL : https://www.cloudskillsboost.google/journeys/118

# Genrative AI 정의

## AI 모델의 분류

- 
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c71b166d-e43a-4cd3-99bf-0f8f3316c7cf/Untitled.png)
    
    - AI : 인간처럼 생각하고 행동하는 기계를 구축하는 이론 및 방법
    - ML : 컴퓨터가 명시적인 프로그램 없이 학습 할 수 있는 능력을 제공함
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c6aedf7e-16a0-4358-bc3f-6892de48b15d/Untitled.png)
    
    - Supervised learning :  라벨링 된 데이터를 학습해서 미래의 값을 예측 함
    - Unsupervised learning :  라벨링 되지 않은 원시 데이터를 그룹 지을 수 있는지 분석 함
    - Deep learning : 인공 신경망을 이용해서 데이터를 처리 및 예측
        - 준 지도학습 (simi-supervised learning)
        - 라벨링 된 데이터 → 신경망이 작업의 기본 개념을 학습하는데 사용
        - 라벨링이 없는 데이터 → 신경망이 새로운 예제를 일반화 하는데 사용
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ec72b9e6-bb2d-4e89-b820-30b0b12e278b/Untitled.png)
    
    - 생성형 AI → Deep learning의 하위 모델
        - 신경망 모델 사용
        - 감독 비 감독 및 준 감독 방법을  사용하여 레이블이 지정된 데이터와 지정되지 않은 데이터를 모두 처리 할 수 있음
    
    - 딥러닝 모델의 분류
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0c2f22a4-f147-4dd4-81ae-cd2225b9f24a/Untitled.png)
    
    - 분류형 모델
        - 분류 및 예측
        - 주로 학습 된 데이터셋이나 라벨링 된 데이터를 이용
        - 데이터간의 관계나 라벨을 이용해서 학습 함
    - 생성형 모델
        - 학습 한 데이터를 이용해서 새로운 데이터를 생성
        - 데이터간의 산포도를 이용해서 주어진 예제와의 유사성을 밝혀 냄
    

## 생성형 AI의 정의

- 
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/07867155-fe4c-486f-a21b-9beb5da1946e/Untitled.png)
    
    - 생성형 AI는 기존의 데이터를 이용해서 새로운 컨텐츠를 만들어내는 AI
    - 기존의 데이터를 학습하는 행위를 교육(Train) 이라 하며, 특정한 통계 모델로 결과를 만들어냄
    - 프롬프트가 제공되면, 생성형 AI는 통계 모델을 사용해서 응답을 예측하고 새로운 컨텐츠를 생성 함
    

### 생성형 AI의 종류

- 
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d3f15719-7c9e-437c-9e36-ac44e70473db/Untitled.png)
    
    - 생성형 언어 모델
        - 트레이닝 데이터를 이용해서 언어의 패턴을 학습 함
        - 문자가 주어지면 다음에 무슨 문자가 올 지 예측
    - 생성형 이미지 모델
        - 디퓨전과 같은 테크닉을 이용해서 새로운 이미지를 만들어 냄
        - 프롬프트 혹은 관련된 이미지가 주어지면, 랜덤한 노이즈를 이미지에 추가하거나 프롬프트 기반의 새로운 이미지를 생성 함
        

### 동작 원리

- 
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3e4cf143-d6a9-417b-9ca5-edb4f077ca06/Untitled.png)
    
    - Transformer 모델링을 사용 (구글 Bard의 경우)
        - Encoder : 입력 시퀀스를 인코딩해서 출력하는 방법을 디코더에 전달
        - Decoder : 전달 받은 데이터를 이용해서 출력 생성
    

### Hallucination

- 
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6eb73799-7eda-4aad-b91f-acb0d7db8010/Untitled.png)
    
    - 환각 현상 :  모델에 의해 생성 된 문법적, 의미적으로 틀린 단어 혹은 문장
    - 원인
        - 모델이 충분한 데이터를 학습하지 못한 경우
        - 모델이 잘못 된 데이터를 학습 한 경우
        - 모델에 컨텍스트를 충분히 입력하지 않은 경우
        - 모델에 규칙이 충분히 주어지지 않은 경우
    

### Prompt

- 
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c122a57e-cd93-4bea-b1af-47b2c0d9b3df/Untitled.png)
    
    - 프롬프트 : LLM에 입력으로 주어지는 문장 → 출력 결과를 생성하는데 사용된다
        - 입력 데이터의 퀄리티가 출력 데이터의 퀄리티에 영향을 준다
    

### Model 종류

- 
    - Text to text : 문장을 입력 받아서 새로운 문장을 생성. 문장간의 매핑을 학습 하도록 훈련 됨
    - Text to image : 문장을 기반으로 이미지 생성. 짧은 설명이 있는 이미지를 이용해서 학습
    - Text to video / Text to 3D : 문장을 기반으로 영상을 생성.
    - Text to task : 문장을 기반으로 특정한 작업을 수행
    
    ### Foundation model
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c277614f-dac1-4e3a-be00-75954d7e983f/Untitled.png)
    
    - 기반 모델 : 각종 입력을 학습해서 다양한 분야에 활용할 수 있다