---
title: "무료 AI API 한도 비교: NVIDIA NIM, Gemini, OpenAI"
date: 2026-12-31 09:45:00 +0900
result: 성공
tools: [Claude]
tags: [AI API, 무료, 비교]
summary: "공식 문서로 무료 한도를 비교했다. NVIDIA와 Gemini는 결제 없이 쓸 수 있고, OpenAI는 사실상 충전이 먼저다."
---

## 왜 해봤나

NVIDIA NIM, Gemini, OpenAI의 API를 무료로 어디까지 쓸 수 있는지 공식 문서 기준으로 비교하고 싶었다.

API는 내가 만든 프로그램이 AI를 불러 쓰는 통로다. 웹에서 쓰는 ChatGPT나 Gemini 앱의 무료 한도와는 다르다.

## 어떻게 했나

Claude에게 세 회사의 공식 문서와 약관을 찾아 읽게 했다. 2026년 12월 31일에 확인한 내용이고, 직접 호출해서 시험한 것은 아니다.

## 결과

| | NVIDIA NIM | Gemini API | OpenAI API |
|---|---|---|---|
| 결제 없이 텍스트 모델 쓰기 | 가능 | 가능 (일부 모델) | 확인한 3개 모델은 불가 |
| 공개된 무료 한도 | 대부분 모델에서 분당 40회까지 | 주요 텍스트 모델은 숫자를 공개하지 않음 | 유해 내용 검사 모델만 분당 250회, 하루 5,000회 |
| 하루 한도 | 문서에서 못 찾음 | 있음. 내 계정 화면에서 확인 | 조건이 맞으면 하루 무료 토큰 |
| 내 한도 보는 곳 | build.nvidia.com 오른쪽 위 | AI Studio의 Rate limit 화면 | 설정의 Limits 화면 |
| 입력 내용을 제품 개선에 사용 | 약관상 가능 | 사용함. 사람이 읽을 수도 있음 | 기본은 사용 안 함. 무료 토큰을 받으려면 공유해야 함 |
| 용도 제한 | 시험과 평가만. 실제 서비스 금지 | 유럽 사용자 대상 서비스는 유료만 | 이번에 따로 조사하지 않음 |

토큰은 AI가 글을 세는 단위다.

### NVIDIA NIM

- 토큰 요금 없이 호출 횟수로만 제한한다. 개인별 한도는 로그인하면 보인다.
- 무료 계정의 한도는 올려주지 않는다고 NVIDIA 포럼 관리자가 답했다.

### Gemini API

- Gemini 3.8 Flash, 3.6 Flash, 3.5 Flash-Lite 등은 입력과 출력이 모두 무료다. 3.1 Pro Preview와 이미지 생성 모델은 무료로 쓸 수 없다.
- 한도는 API 키가 아니라 프로젝트마다 적용된다. 키를 여러 개 만들어도 늘지 않는다.
- 하루 한도는 미국 태평양 시간 자정에 초기화된다. 한국 시간으로 겨울에는 오후 5시, 여름에는 오후 4시다.
- 숫자가 공개된 무료 한도도 있다. 받아쓰기 모델 Gemini Transcribe 1은 분당 30회, 하루 300회다.

### OpenAI API

- "Free" 등급은 있지만 GPT-6 Luna, GPT-5.6 Luna, GPT-5.4 nano는 무료 등급이 "지원 안 함"이다. 나머지 모델은 하나씩 확인하지 않았다.
- 문서에 있는 "Free 등급 월 100달러"는 사용 한도다. 100달러를 공짜로 준다는 뜻이 아니다.
- 데이터를 공유하면 매일 무료 토큰을 주는 제도가 있다. 단, 대상으로 뽑힌 계정만 되고 잔액도 있어야 한다.

| 등급 | 큰 모델 묶음 | 작은 모델 묶음 |
|---|---|---|
| Build (누적 5달러 충전) | 하루 25만 토큰 | 하루 250만 토큰 |
| Launch, Grow (누적 100달러, 500달러 충전) | 하루 100만 토큰 | 하루 1,000만 토큰 |

한도를 넘기는 요청은 그 요청 전체가 유료로 계산된다. 매일 한국 시간 오전 9시에 초기화된다.

### 정리

- 결제 없이 여러 공개 모델을 시험하기에는 NVIDIA NIM이 맞다.
- 결제 없이 Gemini를 쓰려면 Flash 계열을 고르면 된다.
- OpenAI는 5달러를 충전한 뒤 무료 토큰 대상인지 확인하는 순서다. 대상이 아닐 수도 있다.
- NVIDIA와 Gemini는 약관에서 기밀이나 개인 정보를 넣지 말라고 한다.

## 막힌 점

- **Gemini 주요 텍스트 모델의 무료 한도 숫자는 공식 문서에 없다.** 로그인해서 내 화면을 봐야 한다. 인터넷에 도는 숫자는 확인할 수 없어 적지 않았다.
- **NVIDIA의 "무료 크레딧"은 지금도 적용되는지 확인하지 못했다.** 약관에는 크레딧을 줄 수 있다고 되어 있지만, 현재 도움말은 분당 횟수로만 설명한다.
- 다른 회사의 AI로 교차 검증하지는 않았다.

## 다음에 할 것

- 내 계정에 로그인해서 세 곳의 실제 한도 확인하기

## 참고한 자료

- [NVIDIA: build.nvidia.com 도움말](https://build.nvidia.com/) (화면의 물음표 버튼 안 FAQ)
- [NVIDIA: NIM FAQ](https://forums.developer.nvidia.com/t/nvidia-nim-faq/300317)
- [NVIDIA: 무료 한도를 올려주지 않는다는 관리자 답변](https://forums.developer.nvidia.com/t/request-for-nvidia-nim-api-rate-limit-increase-40-200-rpm/369798/3)
- [NVIDIA: API 시험 사용 약관](https://assets.ngc.nvidia.com/products/api-catalog/legal/NVIDIA%20API%20Trial%20Terms%20of%20Service.pdf)
- [Gemini: 사용 한도](https://aistudio.google.com/docs/rate-limits)
- [Gemini: 가격과 무료 모델](https://aistudio.google.com/docs/pricing)
- [Gemini: 추가 약관](https://aistudio.google.com/docs/terms)
- [OpenAI: 사용 한도](https://developers.openai.com/api/docs/guides/rate-limits)
- [OpenAI: GPT-6 Luna](https://developers.openai.com/api/docs/models/gpt-6-luna), [GPT-5.6 Luna](https://developers.openai.com/api/docs/models/gpt-5.6-luna), [GPT-5.4 nano](https://developers.openai.com/api/docs/models/gpt-5.4-nano)
- [OpenAI: 유해 내용 검사 모델](https://developers.openai.com/api/docs/models/omni-moderation-latest)
- [OpenAI: 데이터 공유와 무료 토큰](https://help.openai.com/en/articles/10306912-data-sharing-for-api)
