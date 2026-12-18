![SSAFIT PlayList 음악 추천 화면에서 목표 거리 5 km와 중강도 지속주를 선택한 모습](docs/images/running-goal.png)

**SSAFY 관통 프로젝트**　·　2026.06.22 – 2026.06.26　·　2인 개발

SSAFIT PlayList는 최근 러닝 기록과 오늘의 운동 목표에 맞는 곡을 추천합니다. 좋아하는 곡을 모아 다음 러닝에 쓸 플레이리스트를 만들고 Spotify로 내보낼 수 있습니다.

[서비스 화면](#서비스-화면)　·　[추천 원리](#추천-원리)　·　[역할 분담](#역할-분담)　·　[시스템 설계](#시스템-설계)　·　[로컬 실행](#로컬-실행)

*Docker Compose로 실행한 실제 화면입니다. 데모 계정의 가상 데이터를 사용했으며, 외부 AI 호출 없이 서버에서 운동 계획과 리포트를 생성했습니다.*

## 서비스 화면

**5 km 중강도 지속주**를 선택하면 최근 러닝 기록을 바탕으로 운동 시간과 목표 페이스를 계산합니다. 데모에서는 워밍업 5분, 메인 러닝 23분, 쿨다운 5분으로 총 33분의 계획을 만들었습니다.

![33분 운동 계획과 목표 페이스, 케이던스, 심박수 및 구간별 음악 BPM 범위](docs/images/workout-plan.png)

러닝 기록 8건의 총거리는 **35 km**입니다. 추천곡 10곡을 **5 km 지속주**로 저장하고, 다시 열었을 때 곡 순서가 그대로 유지되는지 확인했습니다.

| 내 러닝 기록 | 저장한 플레이리스트 |
| --- | --- |
| ![내 러닝 기록과 전체 평균 페이스](docs/images/running-records.png) | ![5 km 지속주 플레이리스트와 수록곡 10곡](docs/images/saved-playlist.png) |

<details>
<summary><b>곡별 추천 근거와 러닝 리포트 보기</b></summary>

### 추천곡 상세

곡별 재생 시간과 BPM, 목표 케이던스를 확인할 수 있습니다. 아래는 추천 목록의 첫 네 곡입니다.

![추천곡 목록에 표시된 템포와 케이던스 비교](docs/images/recommended-tracks.png)

### 러닝 리포트

러닝 패턴, 페이스와 강도, 케이던스와 심박, 다음 운동 제안을 한 화면에서 확인합니다.

![데모 기록을 기반으로 서버에서 생성한 요약 리포트](docs/images/running-report.png)

</details>

Spotify 계정을 연결하고 Spotify URI가 있는 곡을 담으면 외부로 내보낼 수 있습니다. 위 데모는 가상 음원을 사용해 내부 저장까지 진행했습니다.

[러닝 기록 화면](frontend/src/views/RunningRecordListView.vue) · [추천 화면](frontend/src/views/RecommendationView.vue) · [플레이리스트 상세 화면](frontend/src/views/PlaylistDetailView.vue)

## 추천 원리

**분당 172걸음을 뛸 때 86 BPM인 곡이 잘 맞는 이유는 뭘까요?**

음악 한 박자에 두 걸음씩 뛰면 1분에 172걸음이 됩니다. 한 박자에 한 걸음씩 달릴 때는 172 BPM인 곡이 같은 리듬을 만듭니다. 이때 음악의 템포와 비교하는 값은 분당 걸음 수(SPM)입니다. 심박수는 템포 계산에서 제외합니다.

![SSAFIT PlayList 데모 러닝 8회에서 케이던스가 158에서 172 SPM으로 변했습니다. 86 BPM에 두 걸음을 맞추면 케이던스 점수는 100점입니다.](docs/images/tempo-match.svg)

아래는 케이던스 점수의 계산 예시입니다. 마지막 데모 기록인 172 SPM을 목표로 가정하고 세 곡을 비교했습니다. 위 운동 계획에서는 구간별 BPM과 곡 길이도 선곡에 반영합니다.

| 데모 음원 | 템포 | 박자당 걸음 수 | 차이 | 케이던스 점수 |
| --- | ---: | --- | ---: | ---: |
| 느린 궤도 | 86 BPM | 2걸음 | 0 SPM | 100점 |
| 푸른 경계 | 170 BPM | 1걸음 | 2 SPM | 90점 |
| 실험용 질주 | 166 BPM | 1걸음 | 6 SPM | 70점 |

곡의 BPM과 그 두 배 중 목표 케이던스에 가까운 값을 선택합니다. 차이가 1 SPM 늘 때마다 100점에서 5점씩 빼며, 최저점은 0점입니다.

**최종 점수**에는 케이던스 60%, 운동 강도 30%, 선호도 10%를 반영합니다. BPM만 빠진 곡은 강도와 선호도만으로 점수를 계산합니다. 남은 가중치의 합이 40%이므로 각각 75%와 25%가 됩니다.

[템포 계산 코드](ssafit/src/main/java/com/ssafy/ssafit/recommendation/policy/CadenceMatchingPolicy.java) · [점수와 가중치 코드](ssafit/src/main/java/com/ssafy/ssafit/recommendation/service/RecommendationScoringService.java) · [추천 설계](docs/recommendation-design.md) · [데모 SQL](ssafit/src/main/resources/sql/demo-snapshot.sql)

## 역할 분담

![WJLee0417 담당은 데이터베이스와 서비스, hjkim1812 담당은 화면과 API입니다.](docs/images/team-roles.svg)

### [@WJLee0417](https://github.com/WJLee0417) · 데이터베이스와 서비스

- **데이터 관리**　MySQL 테이블과 MyBatis 매퍼를 설계하고, 회원 인증과 소유자 권한을 검사했습니다.
- **추천과 리포트**　러닝 지표와 음악 정보를 결합해 곡을 평가하고, 최근 러닝 기록을 집계해 리포트를 생성했습니다.
- **검증**　수정한 행 수가 예상과 일치하는지 확인하고 매퍼 통합 테스트를 작성했습니다.

[매퍼 테스트](https://github.com/WJLee0417/ssafit-playlist/commit/656e6e7b8d3e039bded420b5b89978c655715fe3) · [서비스 검증](https://github.com/WJLee0417/ssafit-playlist/commit/1fa798756c1b1916f2805de5130170b0a5f878e7) · [추천과 리포트](https://github.com/WJLee0417/ssafit-playlist/commit/6da7bf35e56c7b24a79b7d317db7fd9f425fa1f3)

### [@hjkim1812](https://github.com/hjkim1812) · 화면과 API

- **사용자 화면**　JSP 회원 화면과 Vue 기능 화면을 맡고, 러닝 기록과 모임의 목록·상세·입력 화면을 다듬었습니다.
- **API**　Controller와 DTO로 화면에서 주고받는 요청과 응답을 정의했습니다.
- **Spotify**　OAuth 계정 연결과 플레이리스트 가져오기·내보내기를 구현했습니다.

[러닝 화면](https://github.com/WJLee0417/ssafit-playlist/commit/d6ed1ca7841170728c9e31d42221bf72c5807163) · [Spotify 연동](https://github.com/WJLee0417/ssafit-playlist/commit/ed2ff523e7ff77d62ef258a09dd1ee35c6ab4510)

### 함께 맡은 일

Vue와 Spring Boot의 세션 및 API 연동, Spotify 계정 연결과 내보내기 검증, 데모 데이터 준비, 통합 테스트와 발표 시연을 함께 맡았습니다.

[세션과 OAuth 복귀 검증](https://github.com/WJLee0417/ssafit-playlist/commit/f9ce8847da36f4abf6b99c3faa7d450470649228) · [MySQL 기반 E2E 테스트](https://github.com/WJLee0417/ssafit-playlist/commit/bba86bb6d914fdac139e08345fb805bac88f8239)

## 시스템 설계

**Vue 3 · Vite 6 · JSP**　→　**Spring Boot 4 · Java 25**　→　**MyBatis · MySQL 8**

Nginx가 Vue 정적 파일을 제공하고 API 요청을 Spring Boot로 전달합니다. JSP 회원 화면과 Vue 기능 화면은 같은 HTTP 세션을 사용합니다.

### 추천 이력과 러닝 리포트

- **추천 이력**　추천 조건과 결과를 저장해 이전 추천을 다시 볼 수 있습니다. 추천 이력을 삭제해도 이미 저장한 플레이리스트는 유지됩니다.
- **러닝 리포트**　서버가 거리·시간·페이스·케이던스·심박을 집계하고 입력값의 SHA-256 해시로 기존 리포트를 찾습니다. 외부 모델에는 개인 식별 정보를 제외한 집계값을 전달합니다. 호출에 실패하면 서버에서 요약을 만듭니다.

### Spotify 내보내기

Spotify에 목록을 만든 뒤 곡 추가만 실패할 수 있습니다. 이때 이미 발급된 목록 ID와 URL을 보관하고 자동 재시도를 제한해 같은 목록이 중복 생성되는 일을 줄입니다.

[아키텍처](docs/architecture.md) · [데이터 모델](docs/data-model.md) · [AI 러닝 리포트](docs/ai-running-report.md) · [Spotify 연동](docs/spotify-integration.md)

## 로컬 실행

Docker Compose와 빈 MySQL 볼륨을 사용하는 첫 실행 기준입니다. 저장소 루트에서 PowerShell을 엽니다.

~~~powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
~~~

기존 파일이 있다면 그대로 사용합니다. `.env`에 `MYSQL_ROOT_PASSWORD`와 `MYSQL_PASSWORD`를 설정하고, `SSAFIT_DB_PASSWORD`는 `MYSQL_PASSWORD`와 같은 값으로 맞춥니다. 환경 파일은 Git에 올리지 않습니다.

~~~powershell
docker compose up -d --build
docker compose ps
~~~

서비스가 준비되면 [로컬 화면](http://127.0.0.1:5173)에서 데모 전용 계정 `demo_runner` / `ssafit-demo-only`로 로그인합니다.

1. 음악 추천에서 **5 km · 중강도**를 선택하고 생성한 목록을 저장합니다.
2. 러닝 기록에서 **AI 러닝 리포트**를 생성합니다. 기본 설정에서는 서버가 기록을 요약합니다.

새 볼륨에 가상 곡 28개와 러닝 기록 8건이 들어갑니다. 위 두 흐름은 외부 API 키 없이 확인할 수 있습니다. 내보내기를 시험할 때는 Spotify에서 URI가 있는 곡을 가져와 사용합니다.

<details>
<summary>테스트 명령과 외부 연동 범위</summary>

Java 25와 Node.js 22를 기준으로 저장소 루트에서 실행합니다. E2E 테스트에는 실행 중인 서비스와 Playwright 브라우저가 필요합니다.

~~~powershell
Push-Location ssafit
.\mvnw.cmd test
Pop-Location
Push-Location frontend
npm ci
npm run build
npm run e2e
Pop-Location
~~~

매퍼 통합 테스트는 전용 MySQL 테스트 DB에 연결해 실행합니다. 실제 Spotify OAuth와 외부 LLM 호출은 별도 설정 후 검증합니다. 현재 Spotify 토큰은 DB에 저장하므로 운영 전에는 토큰 암호화와 키 관리 방식을 검토해야 합니다.

</details>

[테스트 전략](docs/testing.md) · [Docker Compose](compose.yaml) · [전체 문서](docs/README.md)
