# 남구리 오락실
설치 없이 즐기는 작은 게임들. GitHub 계정: circlenam / 저장소: namgurigame

## 처음 업로드
1. ZIP을 압축 해제합니다.
2. GitHub 저장소에서 Add file → Upload files를 엽니다.
3. 압축 해제한 폴더 **안의 내용 전체**를 업로드합니다. ZIP 자체나 바깥 폴더를 올리지 마세요.
4. 저장소 첫 화면에서 index.html, games.json, games/, images/ 등이 보여야 합니다.
5. Commit changes로 저장합니다.
6. Settings → Pages → Build and deployment에서 Source: Deploy from a branch, Branch: main, Folder: /(root) → Save.
7. 배포 완료 후 https://circlenam.github.io/namgurigame/ 에서 확인합니다.

## 새 게임 추가
1. games/새영문이름/index.html에 게임을 올립니다. 별도 이미지·음원 등이 있으면 동일한 상대 경로로 함께 올립니다.
2. 대표 이미지를 쓰려면 images/새영문이름.jpg에 올립니다. 이미지 없이 시작하려면 image 값을 빈 문자열로 두세요. 기본 카드 그림이 표시됩니다.
3. games.json 맨 앞에 아래 형태의 항목을 추가합니다. 항목 사이 쉼표에 주의하세요. 앞에 놓으면 먼저 표시됩니다.
```json
{
  "id": "new-game",
  "title": "새 게임 이름",
  "category": "순발력",
  "color": "#ffd577",
  "emoji": "🎮",
  "description": "짧은 게임 소개",
  "controls": "게임 조작 설명",
  "url": "games/new-game/index.html",
  "image": "images/new-game.jpg"
}
```
4. 저장하면 메인 목록과 분류가 자동 반영됩니다. 폴더만 올리면 목록에는 표시되지 않습니다.

## 안내
- 게임 원본은 변경하지 않았습니다. play.html이 게임을 담고 돌아가기·조작법·전체화면 버튼을 제공합니다.
- HTML을 더블클릭하면 목록 fetch가 제한될 수 있습니다. GitHub Pages 주소 또는 로컬 웹서버로 확인하세요.
- 원본 게임은 Google Fonts를 불러옵니다. 연결되지 않을 때는 기본 글꼴을 사용합니다.
- 사용자별 기록은 원본 게임의 브라우저 저장 방식에 따릅니다. 통합 온라인 랭킹은 없습니다.
- 인스타 내장 브라우저와 실제 휴대폰에서 터치·소리·저장·전체화면을 최종 확인하세요.
- 인스타 계정 링크, 광고, 분석 추적, 결제는 아직 넣지 않았습니다.
- GitHub Pages는 프로젝트 체험 공개용입니다. 본격 수익형 서비스로 확장하기 전 호스팅 이용 조건을 확인하세요.

## 점검 범위
파일 경로, JSON 목록, JavaScript 문법, 원본 파일 동일성을 검사했습니다. 작업 환경의 브라우저 설치가 차단되어 실제 플레이 및 화면 캡처 점검은 완료하지 못했습니다. 대표 카드는 실제 게임 스크린샷이 아닌 제목·아이콘 디자인입니다. 공개 전 실제 휴대폰에서 플레이를 확인하세요.
