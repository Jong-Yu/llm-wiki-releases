# LLM Wiki 설치 안내

[최신 버전 내려받기](https://github.com/Jong-Yu/llm-wiki-releases/releases/latest) · [소스 코드와 상세 안내](https://github.com/Jong-Yu/llm-wiki)

Windows x64용 무설치(포터블) 앱을 배포합니다. 현재 버전은 **0.11.0**입니다. Mac과 Linux용 앱은 공개하지 않습니다.

## 설치

1. [최신 버전](https://github.com/Jong-Yu/llm-wiki-releases/releases/latest)에서 `LLM-Wiki-0.11.0-windows-x64-portable.zip`을 내려받습니다. 더 새로운 버전이 나왔다면 숫자만 다른 같은 이름의 ZIP을 받습니다.
2. ZIP **전체**를 새 폴더에 풉니다.
3. 폴더 안의 `LLM Wiki.exe`를 실행합니다.

Python, 그림 글자 읽기(OCR), Office 문서 미리보기에 필요한 프로그램이 들어 있어 따로 설치하지 않습니다.

이 앱에는 코드 서명이 없어 처음 실행할 때 Windows 보안 경고가 나올 수 있습니다. 이 저장소에서 받은 파일인지 확인하고 진행 여부를 결정하세요. 함께 올린 `.sha256` 파일로 ZIP이 그대로인지 확인할 수 있습니다.

## AI 준비

1. [Codex CLI](https://learn.chatgpt.com/docs/codex/cli) 또는 [Claude Code](https://code.claude.com/docs/en/setup)를 설치하고 개인 계정으로 로그인합니다.
2. 앱의 **연결 설정**에서 같은 AI를 고르고 **호출 확인**을 누릅니다.

## 로그인

앱을 열고 **계정 이름**과 관리자에게 받은 **서버 주소**를 입력합니다. **접속 코드**는 관리자에게 받았을 때만 넣습니다. 처음이면 **회원가입**을 고릅니다. 앱에는 서버나 문서가 들어 있지 않습니다.

## 새 버전으로 바꾸기

포터블 앱은 자동으로 업데이트되지 않습니다. 진행 중인 작업을 마치고 앱을 완전히 종료한 뒤, 새 ZIP을 새 폴더에 풀어 실행하세요. 기존 계정과 설정은 그대로 쓸 수 있습니다.

문서를 주제별 위키로 정리하는 기능은 앱과 서버가 모두 0.11.0 이상이어야 동작합니다. 0.9.0 이하 앱으로는 PPT, PDF, Word, Excel, 그림을 등록할 수 없습니다.
