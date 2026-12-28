# ExamGuard AI

시험 전 Baseline과 시험 중 Synthetic RF Metadata를 비교하여 지속적인 무선송신 이상징후를 탐지하고 감독관에게 설명하는 서울대학교 ChatGPT Edu 활용 공모전용 PoC입니다.

## 특징
- 완전한 Static Web Application
- 외부 API/CDN/폰트/이미지 의존성 없음
- 별도 Node.js 서버 불필요
- 통신 Payload 미수집
- 부정행위 자동 판정 없음
- Synthetic Data 기반 Simulation Mode

## 로컬 실행
`public/index.html`을 정적 HTTP 서버로 열면 됩니다.

예: Python이 설치된 경우
```bash
cd public
python3 -m http.server 8080
```

## Build
```bash
npm run build
```
`dist/`에 정적 결과물이 생성됩니다. npm dependency 설치는 필요하지 않습니다.

## 서울대학교 GitLab Pages 배포
1. `gitlab.snu.ac.kr`에 빈 repository 생성
2. 소스를 push하고 기본 브랜치를 `main`으로 설정
3. GitLab CI/CD Pipeline의 `build` 및 `pages` job 성공 확인
4. GitLab 프로젝트의 Pages 메뉴에서 URL 확인
5. 브라우저에서 ExamGuard AI 실행

```bash
git init
git add .
git commit -m "Initial ExamGuard AI PoC"
git branch -M main
git remote add origin <YOUR_SNU_GITLAB_REPOSITORY_URL>
git push -u origin main
```

모든 asset은 `./` 상대경로를 사용하므로 project sub-path에서도 동작합니다. 단, 서울대학교 GitLab 버전에 따라 Pages CI 문법이 다를 수 있으므로 Pages job 오류 시 해당 GitLab 버전의 Pages 설정을 확인해야 합니다.

## 데모 순서
1. Baseline 측정 (약 5초)
2. 모의시험 시작
3. 12분에 RF-27 등장
4. 17분부터 HIGH Alert / Zone D 표시
5. ChatGPT Edu 분석 클릭
6. 25~27분 일시적 Upload와 지속 송신 비교
7. 45분 RF-27 종료
8. 60분 Final Report
9. 데모 초기화 후 재실행

## 실제 센서 연계
현재 `public/app.js`의 `point()`가 Synthetic Data Source입니다. 실제 Wi-Fi Monitor/SDR 센서 연계 시 입력 Adapter를 분리하여 동일한 RF event schema를 탐지 로직에 전달하도록 확장할 수 있습니다.
