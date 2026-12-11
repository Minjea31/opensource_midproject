# 독서 감상문 관리 프로그램

2학년 1학기 오픈소스 중간 프로젝트입니다. C 콘솔에서 감상문을 작성·조회·수정·삭제하고, 로컬 도서 목록을 이용해 다음에 읽을 책을 추천합니다.

![감상문 관리 프로그램 메뉴 흐름도](FlowChart/Menu.PNG)

## 기능

| 메뉴 | 동작 | 구현 |
| --- | --- | --- |
| 감상문 작성 | 저자명 폴더에 제목별 텍스트 파일을 저장 | `make_dir_folder()`, `make_write_text()` |
| 감상문 조회 | 저장한 감상문 출력 | `read_text()` |
| 감상문 수정·삭제 | 기존 파일의 내용 수정 또는 삭제 | `edit_text()`, `delete_text()` |
| 도서 추천 | 도서 목록에서 제목과 저자 한 쌍을 무작위 선택 | `recommend_book()` |
| 추천 도서 추가 | 읽고 싶은 책을 `제목//저자명` 형식으로 기록 | `add_recommend_book()` |

## 시작하기

Windows의 Visual Studio 2022에서 [opensource_midproject.sln](opensource_midproject.sln)을 엽니다. [통합 소스](opensource_midproject/opensource_mid_project.c)의 로컬 파일 경로를 확인하고 [도서 목록](opensource_midproject/도서목록.txt)을 추천 기능에서 참조하는 위치에 둡니다.

입출력 설계와 구현 기록은 [흐름도](FlowChart/) 및 [발표 자료](etc/opensource_mid_project_final.pdf)에 정리돼 있습니다.
