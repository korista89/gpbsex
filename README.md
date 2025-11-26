# 경은학교 기대행동 퀴즈

경은학교 학생들을 위한 기대행동 학습 퀴즈 애플리케이션입니다.

## 기능

- 난이도별 퀴즈 (쉬움/어려움)
- 이미지 기반 상황 학습
- 결과 저장 기능
- **관리자 모드: 이미지 업로드 및 이메일 전송**

## 새로운 기능: 이미지 업로드 및 이메일 전송

오른쪽 상단의 "⚙️ 관리자" 버튼을 클릭하면 이미지 업로드 화면이 나타납니다.
- 퀴즈에 사용할 이미지를 선택하고 업로드할 수 있습니다.
- "📧 이메일로 전송" 버튼을 누르면 업로드한 이미지가 korista89@gmail.com으로 전송됩니다.

## EmailJS 설정 방법

이메일 전송 기능을 사용하려면 EmailJS 설정이 필요합니다:

1. [EmailJS](https://www.emailjs.com/)에 가입합니다.
2. 이메일 서비스를 추가합니다 (Gmail 등).
3. 이메일 템플릿을 생성합니다:
   - Template Name: Quiz Image Upload
   - Template Content 예시:
     ```
     Subject: {{subject}}

     To: {{to_email}}

     Message:
     {{message}}

     Images Data:
     {{images_data}}
     ```
4. index.html 파일에서 다음 부분을 수정합니다:
   - `YOUR_PUBLIC_KEY`: EmailJS Public Key로 교체
   - `YOUR_SERVICE_ID`: EmailJS Service ID로 교체
   - `YOUR_TEMPLATE_ID`: EmailJS Template ID로 교체

## 사용 방법

1. 웹 브라우저로 index.html을 엽니다.
2. 난이도를 선택하여 퀴즈를 시작합니다.
3. 질문에 답하고 점수를 확인합니다.
4. 관리자 모드에서 새로운 퀴즈 이미지를 업로드할 수 있습니다.
