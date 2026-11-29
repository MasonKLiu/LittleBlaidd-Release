<p align="center"><img src="images/blaidd-avatar.png" width="128" alt="Blaidd"></p>

# LittleBlaidd — AI 데스크톱 펫 사용 설명서

> **언어 / Languages**: [繁體中文](./README.md) ｜ [简体中文](./README.zh-CN.md) ｜ [English](./README.en.md) ｜ [日本語](./README.ja.md) ｜ **한국어**  
> 플랫폼: Windows 10 / 11 (x64) ｜ 이 저장소는 설치 파일과 사용 설명서만 제공하며 소스 코드는 포함하지 않습니다.

## 다운로드

**[Releases](https://github.com/MasonKLiu/LittleBlaidd-Release/releases/latest)** 에서 받으세요:

| 파일 | 설명 |
| :--- | :--- |
| `LittleBlaidd_x.x.x_x64-setup.exe` | Windows 설치 프로그램 (블레이드 캐릭터 포함) |
| `blaidd.lbchar` | 블레이드 캐릭터 팩 (재설치·업데이트용) |
| `blaidd-onnx-cpu-en.lbvoice` | 블레이드 영어 음성 모델 (선택, CPU 전용). GPT-SoVITS 음성 팩은 공개 배포하지 않습니다. |

## 빠른 시작

1. 설치 프로그램을 실행하고 **LittleBlaidd** 를 시작하면 화면 오른쪽 아래에 블레이드가 나타납니다.
2. 머리·몸·대검을 **왼쪽 클릭**하면 반응하고, 머리 위를 **좌우로 문지르면** 쓰다듬기(귀를 내리고 눈을 감음)가 됩니다.
3. **드래그**로 위치를 옮기고, **오른쪽 클릭**으로 원형 메뉴(대화, 옷장, 음악 리듬, 낮잠, 설정, 종료)를 엽니다.
4. 캐릭터 근처에 마우스를 두면 채팅 입력창이 나타나며, `Alt + Space` 또는 마이크 버튼으로 음성 입력할 수 있습니다.
5. 설정 센터에서 UI 언어를 한국어로 바꿀 수 있습니다.

## 음성 모델·캐릭터 팩 설치

- **`.lbvoice` 음성 모델**: 파일을 **데스크톱의 블레이드에게 드래그**하거나, 「설정 → AI 및 음성 엔진」에서 직접 선택하면 즉시 적용됩니다.
- **`.lbchar` 캐릭터 팩**: 블레이드에게 드래그하거나 「설정 → 캐릭터 및 옷장」의 「캐릭터 팩 선택 (.lbchar)」을 누르세요.

## AI 대화 연결

「설정 → AI 및 음성 엔진」에서:
- **Claude 구독 (추천, API 키 불필요)**: Claude Code 를 설치하고 터미널에서 `claude` 를 한 번 실행해 로그인한 뒤 「내 Claude 구독 원클릭 연결」을 누르세요.
- Google Antigravity(Gemini 구독), Gemini / OpenAI / Claude API 키, 로컬 Ollama / LM Studio 도 지원합니다.
- 상단의 「AI 채팅 테스트」 패널로 연결 상태를 확인할 수 있으며, API 키는 Windows 자격 증명 관리자에 암호화되어 저장됩니다.

## 자주 묻는 질문

- **블레이드를 클릭할 수 없나요?** 「완전 클릭 통과 잠금」이 켜져 있을 수 있습니다. 시스템 트레이 아이콘에서 해제하세요.
- **시선 추적을 끄면** 정면을 바라보기만 하고, 클릭·쓰다듬기·오른쪽 클릭·드래그는 계속 사용할 수 있습니다.
- 설정 파일: `%APPDATA%\com.littleblaidd.desktop\app-settings.json`
