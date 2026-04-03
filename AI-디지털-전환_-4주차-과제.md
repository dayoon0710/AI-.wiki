# 실습 1: 토큰화 체험
## OpenAI Tokenizer 실습
### 실습(2) - 영어 문장 입력 후 토큰 수 확인
<img width="891" height="800" alt="스크린샷 2026-04-03 191521" src="https://github.com/user-attachments/assets/202fee83-ad92-4a3f-816a-9133ce800db0" />

### 실습(3) - 같은 의미의 한국어 문장 입력 후 비교 
<img width="885" height="795" alt="스크린샷 2026-04-03 191603" src="https://github.com/user-attachments/assets/40c347e8-f5e0-487d-b6d5-54bd550dc2a6" />

### 실습(4) - 이모지, 숫자, 특수문자 토큰화 실험 
<img width="902" height="787" alt="스크린샷 2026-04-03 192106" src="https://github.com/user-attachments/assets/461aa83e-3a2a-408a-8250-762077b2af87" />

### < 확인할 점 > 
* 영어 vs 한국어 토큰 수 차이는 몇 배인가? 

=> 영어: 10토큰 // 한국어: 15토큰

> 👉 약 1.5배 (한국어가 더 많음)

* 이모지 하나는 몇 개의 토큰인가? 

=> 문장 + 이모지 포함 : 42토큰 

> 👉 이모지 1개 ≈ 2~4 토큰