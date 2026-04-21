---
name: openai-macos-check
description: OpenAI macOS 앱(ChatGPT Desktop, Codex App, Codex CLI, Atlas) 코드 서명 교체 대응 체크리스트. Axios 침해 사고 예방 조치로 2026년 5월 8일까지 업데이트 필요. 사용자가 "openai 업데이트 체크", "맥 openai 점검" 등을 요청할 때 사용.
---

# OpenAI macOS 앱 업데이트 점검

## 배경

OpenAI가 Axios(서드파티 라이브러리) 침해 사고 예방 차원으로 모든 macOS 앱의 코드 서명 자료를 교체했다. 데이터 유출이나 시스템 침해 증거는 없으며, 순수 예방 조치다. **2026년 5월 8일**까지 macOS 앱을 업데이트해야 한다. iOS/Android/Windows는 영향 없음.

## 진행 방식

체크리스트를 **하나씩** 순서대로 진행한다. 모든 항목을 한 번에 나열하지 말고, 한 항목 확인 → 사용자 응답 → 다음 항목으로 넘어간다. 각 단계에서:

1. 해당 앱을 사용 중인지 먼저 묻는다
2. 사용 중이면 현재 버전 확인 방법 안내 + 업데이트 방법 안내
3. 사용자가 "완료" / "업데이트됨" / "해당없음" 등으로 응답하면 체크 표시하고 다음으로 진행

중간 상태는 TaskCreate/TaskUpdate로 추적한다. 시작할 때 아래 5개 항목을 task로 만든다.

## 체크리스트

### 1. ChatGPT 데스크톱 (macOS)
- 설치 여부: `/Applications/ChatGPT.app` 존재 확인 가능
- 버전 확인: 앱 메뉴 → ChatGPT → About ChatGPT
- 업데이트: 앱 내 자동 업데이트 또는 https://openai.com/chatgpt/download 에서 재설치
- 최소 버전: **OpenAI 공식 공지 원문에서 확인 필요** (이미지에서 잘린 부분)

### 2. Codex App (macOS)
- 설치 여부: `/Applications/Codex.app` 존재 확인
- 버전 확인: About 메뉴
- 업데이트: OpenAI 공식 다운로드 페이지

### 3. Codex CLI
- 설치 여부: 터미널에서 `which codex` 또는 `codex --version`
- 업데이트: 설치 방식에 따라 `npm update -g @openai/codex` 또는 `brew upgrade codex` 등

### 4. Atlas (macOS)
- 설치 여부: `/Applications/Atlas.app` (또는 OpenAI Atlas 명칭) 존재 확인
- 업데이트: 앱 내 업데이트 또는 재설치

### 5. 최종 확인
- 사용 중인 모든 앱 업데이트 완료 확인
- 재시작 후 정상 동작 확인
- OpenAI 공식 블로그 게시물과 교차 검증 (피싱 메일 배제)

## 보조 동작

- **설치 확인이 필요하면** Bash로 `ls /Applications/` 또는 `which <cmd>` 실행해 자동 점검 제안
- **최소 버전 번호가 불확실하면** 사용자에게 메일 원문 또는 OpenAI 블로그 링크를 요청
- **오늘 날짜 기준 기한까지 며칠 남았는지** 안내 (기한: 2026-05-08)
- 모든 항목 완료 시 요약 리포트 한 줄로 마무리

## 톤

간결하게. 한 번에 한 질문. 사용자가 "없어" / "안 써" 하면 바로 다음으로.
