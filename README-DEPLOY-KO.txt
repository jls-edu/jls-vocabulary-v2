JLS VOCABULARY — 화면 표기 정리 최종본 (내부 관리 버전 1.8.1)

[변경 내용]
공통 헤더/사이드바, HOME 제목 아래, 푸터 및 브라우저 탭에서 이전 브랜드 버전 표기 제거.
공식 로고, MASTER THE WORDS 그래픽, 학습 안내 문구 및 FREE PLAY 상태 유지.
사이트 이름 JLS VOCABULARY(브라우저 탭/홈 화면 설치 명칭) 유지.
기존 학습 데이터, 그래픽, 게임 난이도, XP, 계급 및 저장 키 유지.

[배포]
테스트 저장소: jls-edu/jls-vocabulary-v2
v1.8 정상 동작 시 부분 ZIP의 index.html, script.js, site.css를 저장소 루트에 덮어쓰기.
전체 ZIP은 루트의 16개 파일 전부 포함. Commit changes 후 새로고침.
상단 로고 아래와 HOME, 사이드바, 하단에 이전 버전 표기가 없는지 확인.
정식 사이트: https://jls-edu.github.io/jls-vocabulary/ (현재 변경하지 않음).
정식 서비스 전환 전 기존 사이트 백업, 실제 기기 검수 및 저장 정책 확인 필요.

[미완료 사항]
Cloudflare 공식 랭킹 서버 미연동 상태 유지. RANKED PLAY 비활성.
테스트/정식 사이트는 같은 origin의 localStorage를 공유할 수 있음. 저장 키는 기존 기록 보호를 위해 변경하지 않았음.
교재 일부 제목 대응, DSD 단어 데이터 이상 후보, 권장 레벨과 실제 출제 범위 차이는 기존 상태 유지.

[이번 검수]
JavaScript 문법, 원본 대비 변경 파일 4개 확인, Chromium 독립 렌더링 3개 화면 크기×13개 화면/선택 조건=39개 통과, 페이지 실행 오류 없음. 외부 웹폰트 미사용, localStorage 모의, 로컬 파일 직접 로드. 실제 배포/실기기 검수와 구분.
