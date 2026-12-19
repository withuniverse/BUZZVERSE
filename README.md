# BuzzVerse (GitHub + Vercel 배포 패키지)

## 1. GitHub 업로드
1. GitHub에서 새 저장소(Repository)를 만듭니다 (예: `buzzverse`, Private 추천).
2. 저장소 화면에서 **Add file → Upload files**를 누릅니다.
3. 이 압축을 푼 폴더 안의 `index.html`, `manifest.json`, `vercel.json`, `assets/` 폴더를 통째로 끌어다 놓고 **Commit changes**를 누릅니다.

## 2. Vercel 자동 배포 연결 (최초 1회)
1. https://vercel.com 에 GitHub 계정으로 로그인합니다.
2. **Add New → Project**에서 방금 만든 `buzzverse` 저장소를 **Import** 합니다.
3. 설정을 건드리지 않고 그대로 **Deploy**를 누르면 20초 내로 `https://buzzverse-xxx.vercel.app` 주소가 생성됩니다.

## 3. 이후 수정 방법
- 수정된 `index.html` 파일만 GitHub 저장소에 끌어다 덮어쓰기(Commit)하면 Vercel이 10초 만에 자동으로 재배포합니다.
- 스마트폰 브라우저에서 주소를 연 뒤 **홈 화면에 추가**를 누르면 앱처럼 전체 화면으로 쓸 수 있습니다.
