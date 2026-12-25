# Eversoul Offline

[English](README.md) | **한국어** | [日本語](README.ja.md) | [简体中文](README.zh-CN.md)

Eversoul Offline은 에버소울의 게임과 서버를 한 Android 앱(evo_s)에서 실행해요. 이 저장소에는 공개 안내 페이지를 둬요.

- 안내 페이지: <https://evo.everlib.pro>
- 설치 파일: [최신 릴리즈](https://github.com/GarnetRapture/EVO_SP/releases/latest)에서 evo_s APK를 내려받아요. 처음 켤 때 가입을 신청하고, 운영자가 승인하면 플레이할 수 있어요.
- **데이터 이전 문제로 evo_s를 새로 설치해야 해요.** 이전 앱에서 **GM → 서버 데이터 관리 → 서버 전체 백업**을 열고 빈 슬롯을 골라 **이 슬롯에 저장**을 눌러 주세요. `Download/EverSoul/DB`에 새 `slot_*.db` 파일이 생겼는지 확인하고 이전 앱을 종료해 주세요.
- `Download/EverSoul/server_id.txt`를 그대로 두고 같은 기기에 evo_s를 새로 설치해 주세요. 저장된 계정이 없으면 기존 서버 ID와 일치하는 최신 전체 백업을 자동 복원해요. 캐릭터가 보일 때까지 이전 앱을 삭제하지 마세요.
- **게임 에셋은 다시 다운로드해야 해요.** Hugging Face PRO 이용자는 첫 실행 전에 `Download/EverSoul/Hf/hf_token.txt` 파일에 `hf_`로 시작하는 본인의 유효한 토큰만 한 줄로 저장하면 인증 후 다운로드할 수 있어요. 토큰은 공유하지 마세요.
- 소개 페이지 섹션: 정령 일지, 게임 위키, 오프라인 기능(GM 메뉴와 스케줄), 서비스 소식, 플레이 가이드가 한 페이지 안의 섹션으로 들어 있어요. 플레이 가이드는 설치, 첫 실행, 백업과 복원, 파일과 슬롯, 문제 해결을 한국어·영어·일본어·중국어로 안내해요.
- 페이지 언어: 한국어·영어·일본어·중국어(간체)를 지원하고, 주소의 `?lang=ko`, `?lang=en`, `?lang=ja`, `?lang=zh-CN`으로 바로 열 수 있어요.

## 플레이 환경

arm64-v8a를 지원하는 Android 환경에서 실행해요.

| 환경 | 설치 |
| --- | --- |
| Windows · MuMuPlayer | APK 버튼에서 evo_s APK를 선택해요. |
| Windows · LDPlayer | 창에 APK를 끌어 놓거나 Ctrl + 3으로 설치해요. |
| Windows · BlueStacks 5 | 창에 APK를 끌어 놓거나 도구 모음의 APK 설치를 써요. |
| Linux · Waydroid | Wayland 세션에서 `waydroid app install`로 설치해요. |
| Android 휴대폰·태블릿 | 파일 앱에서 APK를 열어 설치해요. |

iOS에서는 이 APK를 설치할 수 없어요. 업데이트 전에는 GM 메뉴에서 DB를 내보내 두세요.

## 버그 제보

1. 먼저 [기존 이슈](https://github.com/GarnetRapture/EVO_SP/issues)에 같은 문제가 있는지 찾아 주세요.
2. [새 이슈](https://github.com/GarnetRapture/EVO_SP/issues/new/choose)를 열고 한국어 버그 제보 양식을 골라 주세요.
3. 다음 5가지를 적어 주세요.
   - 설치한 게임 파일의 이름과 설치한 날짜
   - 플레이하는 기기(MuMu, LDPlayer, 휴대폰 등)
   - 계정의 UID와 닉네임
   - 문제가 생긴 화면, 누른 버튼, 바로 전의 상태와 기대한 결과
   - 문제가 생긴 시각
4. 로그 폴더를 첨부해 주세요. 게임은 실행할 때마다 기기 저장 공간의 `Download/EverSoul/Logs` 안에 새 폴더를 만들고 로그 파일 2개를 남겨요. 문제가 생긴 때의 폴더를 zip 파일로 압축해 이슈에 끌어다 놓아 주세요.
