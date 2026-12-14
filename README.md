# 퇴근길 서울CCTV

출발지와 도착지를 입력하면 **경로**를 찾고, 그 경로 위에 있는 **서울시 교통 CCTV 실시간 영상**을 보여 주는 Android 앱입니다.

<p align="center"><img src="qr.png" alt="다운로드 QR" width="200"></p>

## 다운로드

- QR을 찍거나 [**최신 릴리스**](https://github.com/chowane/seoul-cctv-commute/releases/latest)에서 `SeoulCCTV.apk`를 내려받으세요.
- Android 7.0(API 24) 이상, 인터넷 연결이 필요합니다.

### 설치 방법
1. 폰에서 `SeoulCCTV.apk`를 내려받아 엽니다.
2. "출처를 알 수 없는 앱" 설치 안내가 뜨면, 사용 중인 브라우저/파일 앱에 한해 허용합니다.
3. 설치 후 `퇴근길 서울CCTV`를 실행합니다.

### 파일 확인 (선택)
- APK SHA-256: `0a1a4a532edca6e08275246e92bb8fe23f3c3ad3dd2b3678e52f980ec6ec7502`
- 서명 인증서 SHA-256: `5b476038f24f304b5356cce07d3d28203e62acc708d07ea842cff39bcf8fb7b8`

## 기능
- **전체 CCTV (2×3)**: 경로상 CCTV를 6개씩 페이지로 넘겨 가며 실시간 재생
- **경로 지도**: 경로를 구간별 색(원활·서행·정체)으로 표시하고, 경로 위의 CCTV만 지도에 표시
- **경로 탐색**: 출발·도착지 입력, 자주 가는 곳·최근 검색·저장한 경로, 구간별 CCTV 목록
- 출발지·도착지 날씨

## 알아 둘 점
- **혼잡도 색은 실시간 교통정보가 아닙니다.** 경로 서버가 주는 도로별 예상 속도로 계산한 *추정* 값입니다.
- 이 앱은 **비공식**이며 서울특별시나 TOPIS와 관련이 없습니다.
- 영상·지도·경로·날씨는 제3자 서비스를 이용하며, 각 이용 조건은 제공처를 따릅니다.
- 운전 중에는 화면을 조작하지 마세요.

## 데이터 출처
- CCTV 영상: 서울특별시 교통정보시스템(TOPIS) 공개 스트림
- 경로: OSRM 공개 서버 · 장소 검색: Nominatim
- 지도: © OpenStreetMap contributors, © CARTO, Esri
- 날씨: Open-Meteo

## 개발 정리
- 구조, 동작, 버전 이력, 빌드·배포 방법: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)
