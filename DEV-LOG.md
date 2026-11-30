# 2026-11-22 개발 로그
- front
    - 개발용 View 화면 추가
        - 게시글 작성 화면 (실화면 과 동일), 이미지 업로드 화면 (임시)
        - 실화면과 동일한 경우 별도의 테스트 화면으로 남김.
        - 임시 테스트 화면의 경우 DevTestView를 수정하여 사용
    - 게시글 파일 업로드 (버튼, 드래그 & 드랍, 복사 & 붙이기)
- back
    - 이미지 업로드 기능 추가
    - 마크다운 이미지 노드 추가

# 2026-11-18 개발 로그
- front
    - 게시글 조회 관련 CSS 수정
    - 게시글 조회에서 Table 및 Hr에 대한 CSS 추가
- back
    - Markdown Converter 구조 개선
    - Markdown Converter에 Table 및 Hr 문법 추가

# 2026-11-08 개발 로그
- front
    - 카테고리 및 카테고리 별 게시글 목록 화면 추가
    - 게시글 작성시 카테고리 선택 토글 및 추가 버튼 추가
    - 게시글 화면 및 게시글 작성 화면 디자인 수정
- back
    - CVE 취약점에 따른 버전 업데이트
    - 카테고리 생성, 조회(카테고리 목록, 카테고리 요약 목록, 카테고리 별 게시글 목록) API 추가
        - 카테고리 목록 : 카테고리 ID, 이름
        - 카테고리 요약 목록 : 카테고리 이름, 설명, 게시글 개수 등
    - 게시글 생성, 수정 API 수정 : 카테고리 반영
    - 코드 리팩토링 및 주석 추가
    - API 대폭 수정 : API 명세서 파일 참고

# 2026-11-01 개발 로그
- front
    - 로그인 및 AT 만료시 재발급 로직 추가
    - 게시글 삭제 버튼, 작성 취소 버튼 추가
    - 권한에 맞게 버튼 권한 부여
- back
    - 로그인(Oauth + JWT) 기능 추가
        - JWT 발급, 재발급, 인증 기능
    - 게시글 삭제 API 추가

# 2026-10-23 개발 로그
- front
    - DESIGN.md 추가, 디자인 리팩토링
    - 글쓰기 버튼 추가
    - 미리보기 탭 추가
    - 게시글 작성 시 임시저장 게시글 목록 조회 팝업 추가
    - 한글 태그 조회하지 못하는 문제 수정 : uri encoding 수행 X 문제
- back
    - 게시글 조회 기준을 slug에서 id으로 변경
    - 임시저장 기능(게시글 수정 기능) 추가
    - 게시글 저장 상태 임시저장, 저장 추가

# 2026-10-16 개발 로그 (V1: 완성)
- front
    - 년도별 내 게시글 정렬 기능 추가
- back
    - 버그 수정 : markdown to html에서 발생한 버그 수정

# 2026-10-13 개발 로그
- front
    - 게시글 작성 화면 디자인 구성
    - 게시글 생성 요청
    - 태그 생성 요청
- back
    - 게시글 저장
    - 태그 저장

# 2026-10-05 개발 로그
- front
    - 게시글 상세(`post/{slug}`) 화면 추가
    - 코드 블럭은 Prismjs을 통하여 parsing하고 디자인 직접 추가
- back
    - slug기반 게시글 조회 API 구현
- html-rendeerer (markdown to AST)
    - V1 구현 완료
    - block : ol, ul, code-block
    - inline : inline-code, link 

# 2026-09-27 개발 로그
- front
    - view에서 공통으로 사용되던 상단 header을 component으로 관리되도록 수정
    - tag's Post 목록 화면 구현
    - 404 페이지 추가
- back
    - DB 마이그레이션 도구 flywaydb 추가
    - tag 목록 조회 API 구현
    - post 목록 조회 API 수정
        - tag 관련 하드 코딩에서 조회되도록 수정
- html-renderer (markdown to html)
    - markdown to AST 기본 구조 구현
    - block: Heading 추가
    - inline: Text, Bold, Italic, Strikethrough, Bold&Italic, All bold and italic, Subscript, Superscript, Underline 

# 2026-09-20 개발 로그
- Tag 목록 화면 구현

# 2026-09-13 개발 로그

- POSTS 화면 구현
    - 화면(PostsView) 디자인

- 반응형 구조 구현

- 공통 기능
    - icon 별도 컴포넌트로 관리
    - 스크롤시 최상단으로 이동하는 버튼 추가
    - BlogLayout 디자인 수정 