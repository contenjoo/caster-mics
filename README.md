# Caster Mics

Mac에서 음성을 인식하고 참석자의 휴대폰에 번역 자막을 표시합니다. 진행자는 Mac에 앱을 설치하고, 참석자는 QR 또는 여섯 글자 참가 암호로 웹에서 입장합니다.

[Mac용 설치 파일과 버전 정보](https://github.com/contenjoo/caster-mics/releases) · [설치 안내](https://contenjoo.github.io/caster-mics/) · [참석자 입장](https://caster-live.vercel.app/join)

## 0.2.2 변경 사항

- 휴대폰 이름에 ‘다온’만 입력하고 한국어로 “제 이름은 윤다온입니다”라고 소개하면 Mac 기본 번역은 인식한 ‘윤다온’을 한글로 유지합니다. 참가자 표시 이름은 그대로입니다.
- 방을 열기 전 Mac의 **이름·고유명사**에 단체명과 제품명을 쉼표로 구분해 입력하세요. `Canva=캔바`처럼 발음을 함께 등록할 수 있습니다. 음성 인식 결과에 따라 표기가 달라질 수 있습니다.

[0.2.2 설치 파일](https://github.com/contenjoo/caster-mics/releases/download/v0.2.2/Caster-Mics-0.2.2.dmg) · [SHA-256 확인 파일](https://github.com/contenjoo/caster-mics/releases/download/v0.2.2/Caster-Mics-0.2.2.dmg.sha256) · [버전 정보](https://github.com/contenjoo/caster-mics/releases/tag/v0.2.2)

기존 사용자는 진행 중인 모임을 마치고 앱을 완전히 종료한 뒤 교체하세요.

## 처음 시작하기

- **Mac**에서 DMG를 열고 Caster Mics를 응용 프로그램 폴더로 옮깁니다. Whisper와 다국어 모델이 앱에 포함되어 있습니다.
- **휴대폰으로만 말하려면** 첫 화면에서 ‘휴대폰 마이크만’을 고릅니다. 언어를 고르고 음성 처리 방법을 참석자에게 알린 뒤 ‘시작’을 누릅니다.
- **참석자**는 휴대폰에서 QR을 찍고 위에서 읽을 언어, 아래에서 말할 언어를 선택합니다. ‘누르고 말하기’로 안내를 확인하고 ‘동의하고 마이크 켜기’를 누릅니다. 마이크를 허용한 뒤 다시 누른 채 말하고 손을 뗍니다. iPhone 미러링은 먼저 종료하세요.
- **진행자**가 ‘끝내기’를 누르면 방과 참가 암호가 만료됩니다.

Apple Silicon 또는 Intel이 탑재된 macOS 14 이상 Mac과 인터넷 연결이 필요합니다. macOS 15 이상에서는 지원하는 언어를 내려받아 Mac 기본 번역을 쓸 수 있습니다. macOS 14에서는 본인의 Claude Code 로그인 또는 GPT API 키가 필요하며 서비스 이용료가 발생할 수 있습니다.

## 설치 전에 확인하세요

이 앱은 프로젝트 자체 인증서로 서명했고 Apple 공증을 받지 않았습니다. 처음 열 때 macOS가 개발자를 확인할 수 없다고 표시할 수 있습니다. 배포 파일과 SHA-256을 대조하고 [Apple의 앱 실행 안내](https://support.apple.com/ko-kr/102445)를 확인하세요. 손상 또는 악성 프로그램 경고가 나타나면 실행하지 마세요.

휴대폰에서 보낸 발언은 Caster를 거쳐 진행자 Mac으로 전달됩니다. 서버의 음성은 수신 확인 후 또는 최대 2분 뒤 지워집니다. 원문과 번역은 Caster를 통해 방에 표시됩니다. Mac 기본 번역은 기기에서 동작합니다. Claude나 GPT를 설정하면 번역할 글자가 해당 사업자에게 전송됩니다.

## English

[Installation guide](https://contenjoo.github.io/caster-mics/en.html) · [Download for Mac](https://github.com/contenjoo/caster-mics/releases) · [Join a room](https://caster-live.vercel.app/join)

In 0.2.2, Mac translation can preserve full names in Korean introductions. Hosts can register product names and pronunciations before a session.

The app includes Whisper and its multilingual model. The Mac interface is in Korean. A host runs the Mac app and participants use their phone browser. The app is signed with a project-specific certificate and has not been notarized by Apple. See [Apple's safety guidance](https://support.apple.com/en-us/102445).
