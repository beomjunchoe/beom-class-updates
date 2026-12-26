# 범수업분석 (BEOM Class)

수업 녹음을 다시 듣고, 수업을 꼼꼼히 함께 살펴보는 교사 자기장학 도구입니다(Windows).
기본 녹음·전사는 선생님 PC에서 처리합니다. **외부 AI 장학은 선택 기능**입니다.

- 외부 AI 장학을 실행하면 보내기 화면에서 확인한 전사문, 수업 정보, 지도안, 분석 지표, 이전 수업 요약 등이 선택한 AI 제공사로 전달될 수 있습니다. 이름 가리기만 믿지 말고 학생을 알아볼 수 있는 발언과 학교·학급 정보까지 확인하세요. 전송이 허용되지 않은 자료라면 보내지 마세요.
- 휴대폰에서 녹음을 가져올 때는 신뢰할 수 있는 네트워크에서 본인 PC의 QR만 사용하고, 전송이 끝나면 연결 창을 닫으세요.
- 수업 기록을 삭제해도 직접 보관한 원본 녹음·내보낸 파일·별도 백업까지 지워지지는 않습니다. 오류를 문의할 때는 수업 자료나 인증 정보를 첨부하지 마세요.

## 내려받기

[Releases](https://github.com/beomjunchoe/beom-class-updates/releases/latest)에서 **`BeomClass-<버전>.zip`** 을 받아
압축을 모두 푼 뒤 `설치.exe`(또는 바로 쓰려면 `범수업분석.exe`)를 실행하세요.
Windows가 경고하면 실행을 멈추고 배포 출처와 파일을 확인하세요. 학교 보안 정책에 따라 담당자 확인이 필요할 수 있습니다.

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

