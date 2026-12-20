# 범수업분석 (BEOM Class)

수업 녹음을 다시 듣고, 수업을 꼼꼼히 함께 살펴보는 교사 자기장학 도구입니다(Windows).
녹음과 분석은 모두 선생님 PC 안에서 처리하며, 어디로도 수업 기록을 보내지 않습니다.

## 내려받기

[Releases](https://github.com/beomjunchoe/beom-class-updates/releases/latest)에서 **`BeomClass-<버전>.zip`** 을 받아
압축을 모두 푼 뒤 `설치.exe`(또는 바로 쓰려면 `범수업분석.exe`)를 실행하세요.
처음 실행할 때 “Windows의 PC 보호” 창이 뜨면 **추가 정보 → 실행**을 누릅니다(코드 서명이 없어서 뜨는 창입니다).

## 이 저장소

설치 파일과 자동 업데이트용 파일만 둡니다. 설치된 범수업분석은 켤 때 이 저장소의 최신 Release에 있는
`update.json`을 읽어 새 버전을 받아 둡니다(수업 기록과 전사 모델은 그대로).

| 파일 | 용도 |
|---|---|
| `BeomClass-<버전>.zip` | 처음 설치하는 분이 받는 파일(전사 모델 포함) |
| `BeomClass-<버전>-update.zip`, `update.json` | 자동 업데이트용(직접 받을 필요 없음) |
| `BeomClass-<버전>-FFmpeg-source.zip` | 함께 들어 있는 FFmpeg(LGPL 2.1+)의 소스와 빌드 방법 |

## 라이선스

범수업분석: Apache License 2.0, Copyright 2026 최범준 (Beomjun Choe).
함께 들어 있는 구성요소(FFmpeg LGPL 2.1+, libopus BSD, whisper.cpp MIT, Pretendard OFL, Python PSF 등)의 라이선스는 ZIP 안의 `LICENSE`, `NOTICE`, `legal/`에 있습니다.
