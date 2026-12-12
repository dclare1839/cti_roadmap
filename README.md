# CTI 엔터프라이즈 에이전트 6개월 로드맵

저장소 루트에서 `python3 -m http.server 8000`을 실행한 뒤 브라우저로 http://localhost:8000 에 접속합니다. 빌드가 필요 없습니다.

## GitHub Pages

1. index.html, styles.css, .nojekyll을 main 브랜치 루트에 커밋하고 GitHub에 푸시합니다.
2. 저장소 Settings → Pages → Build and deployment에서 Deploy from a branch를 선택합니다.
3. main과 /(root)를 선택하고 Save를 누릅니다. 배포 완료 후 Pages에 표시되는 주소를 엽니다.

진행률과 메모는 현재 브라우저의 localStorage에만 저장됩니다. 기존 HTML 파일에서 이전하거나 다른 기기에서 이어갈 때는 JSON을 내보내고 새 사이트에서 가져오세요. 가져오면 현재 기록이 교체됩니다. 같은 도메인의 다른 Pages 프로젝트와 저장소를 공유하므로 민감한 정보는 기록하지 마세요.
