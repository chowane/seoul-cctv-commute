# 퇴근길 서울CCTV — 개발 정리

출발지·도착지를 입력하면 경로를 찾고, 경로 위의 서울시 교통 CCTV(TOPIS) 실시간 영상을 보여 주는 앱.
PC 웹(Flask + PyInstaller exe)과 Android APK 두 가지로 만들었다. 현재 배포 버전은 **Android v2.0.2**.

---

## 1. 구성

| 구분 | 설명 |
|---|---|
| PC 웹 앱 | Flask 서버 + 정적 웹(대시보드), PyInstaller로 exe 빌드 |
| Android 앱 | Kotlin 앱. 안에 작은 HTTP 서버와 웹 화면(assets)을 함께 담음 |
| 이 저장소 | README, QR, 릴리스(APK)만 공개. 소스 코드와 API 키 파일은 올리지 않음 |
| 다운로드 | [최신 릴리스](https://github.com/chowane/seoul-cctv-commute/releases/latest) (QR이 이 주소를 가리킴) |

## 2. Android 앱 구조

- **`SetupActivity`(실행 화면)**: 서비스를 시작하고 `/api/health`가 응답할 때까지 기다린 뒤 `MainActivity`를 연다.
- **`CctvServerService`**: 앱 안에서 `127.0.0.1:5090` HTTP 서버(NanoHTTPD)를 띄운다. `ensureServer()`가 서버가 죽었으면 되살린다.
- **`CctvHttpServer`**: assets의 웹 화면 서빙, `/api/routes`(경로·CCTV 선별), TOPIS 캐시(`topis_cache.json`, 497대) 제공.
- **`MainActivity`**: WebView가 `http://127.0.0.1:5090/`를 표시. 당겨서 새로고침(SwipeRefreshLayout) 포함.
- 화면은 `assets/index.html` + `static/js/dashboard.js`, `map_controller.js`, `weather_panel.js`, HLS 재생 등.
- 하단 탭 3개: **전체 CCTV (2×3)**, **경로 지도**, **경로 탐색**.

## 3. 핵심 동작

### 경로와 CCTV 선별
- 경로: OSRM 공개 서버(`steps=true`)에서 받는다. 장소 검색은 Nominatim.
- CCTV는 경로에서 **버퍼 0.3km** 안에 있는 것만 보여 준다. 

### 혼잡도 색 (경로 지도)
- 구간별 예상 속도로 색을 나눈다: **원활 ≥40km/h, 서행 ≥20km/h, 정체 <20km/h**.
- 경로 서버가 주는 도로별 예상 속도로 계산한 **추정값**이며 실시간 교통정보가 아니다(화면과 README에 명시).
- 지도에는 경로 위 CCTV만 마커로 표시한다.

### 전체 CCTV 탭 (2×3)
- 한 페이지 6개(2열×3행), 페이지 단위로 위아래 스와이프(CSS scroll-snap).
- 보이는 페이지의 영상만 재생하고, 탭을 떠나면 스트림을 해제한다. 카드를 누르면 상세 모달에서 재생.
- 하단 날씨 패널(Open-Meteo): 현재 기온·습도·바람·강수, 시간별 6칸, 출발/도착 날씨. 높이는 실물 2.5cm(`cmpx`로 보정).

### 경로 탐색 탭
- 출발지/도착지 입력, 교환 버튼, 경로 탐색 버튼.
- **자주 가는 곳**: 칩 목록. 마지막으로 누른 입력칸(출발/도착)에 값을 채운다(자동 탐색 안 함). 편집 모드에서 추가·삭제.
- **최근 검색**: 성공한 탐색을 자동 기록(최대 20개, 5개 표시 + 더보기, 개별/전체 삭제). 항목을 누르면 두 칸을 채우고 바로 탐색.
- **저장한 경로**: 현재 출발·도착 저장, 3개 표시 + 모두보기. 처음 실행 때 예전 "빠른 경로" 6개를 옮겨 둠.
- 위 세 목록은 기기 안 localStorage에만 저장된다(서버로 전송되지 않음).

## 4. 버전 이력

| 버전 | 내용 |
|---|---|
| 2.0.0 | 첫 서명 릴리스. 혼잡도 색 경로, 경로상 CCTV만 표시, "구간 관제" 탭 제거(상세 모달로 대체), 서버 자동 복구 |
| 2.0.1 | 전체 CCTV 화면에서 이전 페이지로 스와이프하면 앱이 새로고침되던 문제 수정 (새로고침은 상단 헤더 60dp에서 시작한 당기기에만 반응) |
| 2.0.2 | 경로 탐색 탭을 자주 가는 곳/최근 검색/저장한 경로 구성으로 변경, 전체 CCTV 2×3(6개씩), 날씨 패널 1/2 축소, 자주 가는 곳 칩이 선택한 칸에 입력 |

## 5. 빌드·배포 방법

### Android
```
gradlew.bat assembleRelease
→ app/build/outputs/apk/release/app-release.apk
```
- 서명은 로컬 키 설정 파일을 읽어 자동 적용(v2 서명, minSdk 24, targetSdk 34, R8 미사용).
- 버전은 `app/build.gradle`의 `versionCode`/`versionName`(현재 4 / 2.0.2). 업데이트는 **같은 서명 키**여야 덮어쓰기 설치된다.

### GitHub 릴리스
1. 빌드한 APK를 `SeoulCCTV.apk` 이름으로 복사, SHA-256 계산.
2. 저장소 README의 APK 해시 갱신 후 push.
3. `gh release create vX.Y.Z SeoulCCTV.apk --repo chowane/seoul-cctv-commute --latest`
4. QR은 `releases/latest`를 가리키므로 바꿀 필요 없음.
- 서명 인증서 SHA-256: `5b476038f24f304b5356cce07d3d28203e62acc708d07ea842cff39bcf8fb7b8`

### PC 웹 앱
- Flask 서버와 로컬 설정 파일로 실행, PyInstaller로 exe 빌드.
- 경로 지도 CCTV 마커 수정(경로상 CCTV만 표시)과 버퍼 0.3 적용 완료. 새 경로 탐색 구성·2×3 변경은 **앱에만** 적용했고 PC 웹에는 적용하지 않았다.

## 6. 테스트·확인 방법
- Android 에뮬레이터에 APK를 설치해 화면 캡처로 확인.
- 실제 폰 설치도 확인함(v2.0.0).

## 7. 알려진 문제·주의사항
- **미확인**: 헤더에서 아래로 당겨 새로고침이 되는지, 2×3의 마지막 페이지(6개 미만) 표시와 이전·다음 버튼 동작, 최근 검색 "더보기"·저장한 경로 "모두보기" 펼침, 최근 검색·저장한 경로 항목을 눌렀을 때 실제 탐색이 이어지는지(자주 가는 곳 칩이 선택한 칸에 입력되는 것만 확인).
- 빠른 스와이프 시 여러 페이지를 한 번에 넘길 수 있음(scroll-snap 특성). `scroll-snap-stop: always`로 막을 수 있으나 적용 전.
- 배지 문구 `전체구간 20 CCTV ( 개 )`에서 숫자 뒤 단위가 어긋나 보이는 표시 버그가 남아 있음.
- `cctv_player.js`는 더 이상 쓰지 않지만 파일은 남겨 둠.
- 한 화면에서 동시 재생 영상이 6개로 늘어 데이터·배터리 사용이 큼.
- 날씨 패널 글자가 작아 폰에서 읽기 불편할 수 있음.
- 앱은 `usesCleartextTraffic=true`(로컬 127.0.0.1 http 때문), `allowBackup=true`.
- 폰에서 "앱이 설치되지 않음"이 나왔을 때는 예전 디버그 빌드와 서명 충돌이 원인일 수 있어, 기존 앱을 지우고 설치하면 해결된다.

## 8. 정책·법적 검토 메모
- **TOPIS 공개 API**: 안내 페이지에 비영리 이용 조건이 있음. 상업적 배포·광고 수익화 전 확인 필요.
- **지도·경로·검색**: CARTO/Esri/OSM 타일, OSRM 공개 서버, Nominatim 이용 약관 준수 필요(출처 표기는 README에 있음). 공개 서버는 대량·상업 사용에 제한이 있다.
- **AdSense**: 이 사이트를 AdSense에 올릴 때는 "가치 낮은/복제 콘텐츠", 앱·WebView 정책, 외부 영상 스트림 권리가 문제가 될 수 있다는 점을 검토했다.
- **비공식 앱**: 서울특별시·TOPIS와 무관함을 README에 명시. 혼잡도는 추정값임을 명시.
- **Google Play 외 배포**: 개발자 인증 요구는 2026-09-30 일부 국가(BR/ID/SG/TH)부터, 전 세계는 2027년 예정. 한국은 해당 시점 이후 확인 필요.

## 9. 앞으로 할 만한 일
- 위 "미확인" 항목 폰에서 확인.
- README에 "설치가 안 될 때" 안내 추가.
- 배지 문구 버그 수정, 사용하지 않는 `cctv_player.js` 정리.
- PC 웹에도 같은 경로 탐색 구성·2×3 적용 여부 결정.
- Play 스토어 배포 시 AAB 빌드, TOPIS·지도 약관 재검토.
