# EngFocusPresenter - Vercel Static Deploy

이 폴더는 **빌드가 전혀 필요 없는 정적 배포용 프로젝트**입니다.

## 구성
- `index.html`
- `assets/` : 이미 빌드된 JS/CSS 파일
- `vercel.json` : Vercel이 **빌드/설치 없이** 루트 파일을 바로 서빙하도록 설정

## GitHub 업로드 방법
1. 이 ZIP 파일을 압축 해제합니다.
2. 압축 해제 후 보이는 파일들을 GitHub 저장소 **루트**에 업로드합니다.
3. 업로드 후 저장소 최상위에 다음이 보여야 합니다.
   - `index.html`
   - `assets/`
   - `vercel.json`
   - `README.md`

## Vercel 연동 방법
1. Vercel에서 **Add New → Project**를 선택합니다.
2. GitHub 저장소를 Import 합니다.
3. Framework Preset은 **Other**로 두거나, `vercel.json` 설정을 그대로 사용합니다.
4. Build Command / Install Command / Output Directory는 별도 입력하지 않아도 됩니다.
5. Deploy를 누르면 됩니다.

## 핵심
- 이 프로젝트는 **정적 파일만** 포함합니다.
- `package.json`이 없으므로 npm 설치가 일어나지 않습니다.
- `vercel.json`에서 `framework: null`, `installCommand: ""`, `buildCommand: ""`, `outputDirectory: "."`로 설정되어 있어 빌드 오류 가능성을 크게 줄입니다.
