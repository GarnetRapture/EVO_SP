# Eversoul Offline

[English](README.md) | **한국어** | [日本語](README.ja.md) | [简体中文](README.zh-CN.md)

Eversoul Offline은 에버소울의 게임과 서버를 한 Android 앱(evo_s)에서 실행해요. 이 저장소에는 공개 안내 페이지를 둬요.

- 안내 페이지: <https://evo.everlib.pro>
- 설치 파일: evo_s APK는 별도로 제공하지 않아요.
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

끝난 실행의 로그는 24시간이 지나면 자동으로 지워져요. 문제가 생기면 바로 그 폴더를 다른 곳에 복사해 두세요. 마지막으로 정상 동작한 화면과 그다음에 누른 버튼을 기억해 두시면 원인을 빨리 찾을 수 있어요.
