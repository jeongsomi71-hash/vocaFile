# vocaFile (Word Quest 10000 / 벅스보카 공개 배포 저장소)

코드 저장소(`EnglishVocaGame`)는 비공개(Private)로 유지하면서, 사용자 배포 페이지·개인정보처리방침·Google Play 테스트 안내를 제공하기 위한 공개(Public) GitHub Pages 저장소입니다.

## 구성 파일
- `index.html`: 앱 소개 및 최신 Android APK 다운로드 페이지 (`GitHub Releases` 연동)
- `privacy.html`: Google Play / App Store 등록용 개인정보처리방침 (`https://jeongsomi71-hash.github.io/vocaFile/privacy.html`)
- `tester.html`: Google Play 비공개 테스트 참여 안내 페이지
- `app-icon.png`: 앱 아이콘 에셋

## GitHub 초기 연결 & Pages 설정 방법
1. GitHub에서 **Public** 저장소 `vocaFile` 생성 (`https://github.com/jeongsomi71-hash/vocaFile`)
2. 아래 명령으로 로컬 푸시:
   ```powershell
   git remote add origin https://github.com/jeongsomi71-hash/vocaFile.git
   git push -u origin main
   ```
3. GitHub 저장소 **Settings → Pages → Build and deployment**에서 `Branch: main / (root)` 선택 후 저장.
4. APK 파일(`bugsvoca-app.apk`)은 Git에 직접 넣지 말고 저장소 우측 **Releases → Draft a new release**에 첨부(자산 파일명: `bugsvoca-app.apk`)하면 `index.html` 다운로드 버튼이 자동으로 최신 릴리즈를 가리킵니다.
