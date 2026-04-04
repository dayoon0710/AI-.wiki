# 실습 1: 토큰화 체험
## OpenAI Tokenizer 실습
### 실습(2) - 영어 문장 입력 후 토큰 수 확인
![](이미지URL
<img width="891" height="800" alt="스크린샷 2026-04-03 191521" src="https://github.com/user-attachments/assets/8dec40e2-4438-4847-9735-a4991fb84477" />
)
### 실습(3) - 같은 의미의 한국어 문장 입력 후 비교 
![](이미지URL)
<img width="885" height="795" alt="스크린샷 2026-04-03 191603" src="https://github.com/user-attachments/assets/c07fc419-65d7-46ad-9e88-a41b9ed403cc" />


### 실습(4) - 이모지, 숫자, 특수문자 토큰화 실험 
![](이미지URL)
<img width="902" height="787" alt="스크린샷 2026-04-03 192106" src="https://github.com/user-attachments/assets/11046bc7-3bcb-4bf6-9655-544eb47031f4" />


### < 확인할 점 > 
* 영어 vs 한국어 토큰 수 차이는 몇 배인가? 

=> 영어: 10토큰 // 한국어: 15토큰

> 👉 약 1.5배 (한국어가 더 많음)

* 이모지 하나는 몇 개의 토큰인가?
<img width="891" height="800" alt="스크린샷 2026-04-03 191521" src="https://github.com/user-attachments/assets/1b728299-40c0-4610-8d4b-f90ad1558c57" />
 

=> 문장 + 이모지 포함 : 42토큰 

> 👉 이모지 1개 ≈ 2~4 토큰