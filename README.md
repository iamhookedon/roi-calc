# 자동화 투자 회수 계산기 (roi-calc)

자동화 장비가 대신하는 인원과 투자 회수 기간을 계산하는 도구입니다.
설치형 웹앱(PWA)이라 휴대폰·PC 홈 화면에 추가해 쓸 수 있습니다.

## 여는 방법

정적 HTML이라 **빌드가 필요 없습니다.** `index.html`을 브라우저로 열면 바로 동작합니다.

> 홈 화면 설치·오프라인 캐시(서비스 워커)는 `file://`이 아니라 `https://` 또는 `localhost`로 열 때 동작합니다.

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 계산기 본체 (HTML·CSS·JS 단일 파일) |
| `manifest.json` | PWA 설치 정보 (이름, 색상, 아이콘 목록) |
| `sw.js` | 서비스 워커 (오프라인 캐시) |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | 앱 아이콘 |
| `apple-touch-icon.png` | iOS 홈 화면 아이콘 |

## 협업 규칙

작업 방식은 [CLAUDE.md](CLAUDE.md)를 참고하세요.
